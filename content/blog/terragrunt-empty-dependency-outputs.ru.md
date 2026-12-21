---
title: "В Terragrunt 1.3 fallback из try() доезжает до apply"
date: 2026-12-21
slug: terragrunt-empty-dependency-outputs
excerpt: "В Terragrunt 1.3 зависимость, которую ещё не применяли, отдаёт пустые outputs, и всё, что читается через try(), lookup() или can(), уходит в apply с fallback-значением; разбираем, как найти такие места до апгрейда."
tags: [Terragrunt, Terraform, IaC, DevOps, PlatformEngineering]
---

# В Terragrunt 1.3 fallback из try() доезжает до apply

Бывают ошибки, которые бесят ровно до того дня, когда исчезают. Тогда и выясняется, что они держали. `detected no outputs` из таких. Годами она останавливала любой юнит Terragrunt, чью зависимость ещё ни разу не применяли, как бы аккуратно вы ни заворачивали output в `try()`.

Terragrunt 1.3.0-rc1 вышел 15 декабря 2026 года, и для большинства конфигураций этой ошибки больше нет. Сделано это сознательно, и в целом правильно. Но теперь fallback из `try()`, который вы писали совсем под другой случай, может попасть в настоящий `apply`. В релиз-нотах об этом есть плашка с предупреждением, и её легко пролистать.

<details class="deck-details">
<summary><span class="deck-chevron">▸</span>Версия на 60 секунд: пролистайте дек<span class="deck-hint">7 слайдов · листайте →</span></summary>
<div class="deck" data-deck>
<div class="deck-track">
<section class="deck-slide ds-cyan"><span class="ds-kicker">Что поменялось</span><h3 class="ds-title">Нет outputs больше не ошибка</h3><p class="ds-body">В 1.3 <code>dependency</code> на юнит, который ни разу не применяли, отдаёт пустой объект, а не падает с <code>detected no outputs</code>.</p></section>
<section class="deck-slide ds-warn"><span class="ds-kicker">Подвох</span><h3 class="ds-title">try() теперь берёт fallback</h3><p class="ds-body"><code>try(dependency.vpc.outputs.vpc_id, "default")</code> вычисляется в <code>"default"</code>, и <code>apply</code> идёт с ним.</p></section>
<section class="deck-slide"><span class="ds-kicker">Правило</span><h3 class="ds-title">Какой try() опасен</h3><p class="ds-body">Зависимость стоит первым аргументом, и больше её никто напрямую не читает. Прямые ссылки по-прежнему падают.</p></section>
<section class="deck-slide ds-err"><span class="ds-kicker">Живой каталог</span><h3 class="ds-title">76 блоков, 25 строк, 3 под ударом</h3><p class="ds-body">Одну из трёх писали под кластеры с выключенным Karpenter. В 1.3 она срабатывает и тогда, когда Karpenter просто ещё не применён.</p></section>
<section class="deck-slide ds-warn"><span class="ds-kicker">Вторая ловушка</span><h3 class="ds-title">outputs без allowed_commands</h3><p class="ds-body">Новый блок <code>outputs</code> отдаёт моки всем командам, включая <code>apply</code>, если их не ограничить.</p></section>
<section class="deck-slide ds-cyan"><span class="ds-kicker">До апгрейда</span><h3 class="ds-title">Grep, ограничить, валидатору не верить</h3><p class="ds-body"><code>hcl validate --outputs-mocked</code> пропускает ссылки внутри <code>try()</code>. Grep остаётся на вас.</p></section>
<section class="deck-slide ds-ok"><span class="ds-tag">вывод</span><h3 class="ds-title">Fallback — это решение</h3><p class="ds-body">Fallback в <code>try()</code> — это значение, которое вы согласились задеплоить.</p></section>
</div>
</div>
</details>

## Что поменялось в 1.3

Релиз-кандидат 1.3 закрывает четырнадцать экспериментов. Один из них — `empty-dependency-outputs`. До него блок `dependency`, который смотрел на юнит без state или со state без outputs, валил весь запуск, если для текущей команды не было `mock_outputs`. Теперь `dependency.<name>.outputs` в такой ситуации просто пустой объект.

Причина понятная. Блок `dependency` можно держать только ради порядка запуска, ничего из него не читая, а вместе с блоком `expansion` ставить юнит после целого вычисляемого набора юнитов:

```hcl
dependency "upstream" {
  expansion {
    for_each = toset(["../vpc", "../rds"])
  }

  config_path = each.value
}
```

Раньше для этого нужен был отдельный блок `dependencies`. Ладно. Важнее следующая фраза в релиз-нотах: конфигурация, которая читает output «only through `try`, `lookup`, or `can`, now runs where it failed with `detected no outputs` before, `apply` included». И плашка с предупреждением:

```hcl
# While vpc is not applied, this evaluates to "default",
# and apply runs with that value.
vpc_id = try(dependency.vpc.outputs.vpc_id, "default")
```

<div class="viz-label">vpc ещё ни разу не применяли</div>
<div class="flow">
<div class="flow-step" style="--fs-accent: var(--color-cyan)"><span class="fs-probe">outputs = {}</span><span class="fs-role">зависимость отдаёт пустой объект вместо ошибки</span></div>
<div class="flow-arrow">→</div>
<div class="flow-step" style="--fs-accent: var(--color-warn)"><span class="fs-probe">try() берёт fallback</span><span class="fs-role"><code>vpc_id</code> нет, побеждает второй аргумент</span></div>
<div class="flow-arrow">→</div>
<div class="flow-step" style="--fs-accent: var(--color-err)"><span class="fs-probe">apply идёт</span><span class="fs-role">с <code>"default"</code> в качестве настоящего input</span></div>
</div>

До 1.3 та же строка на `apply` ничего не ломала. Зависимость падала раньше, чем `try()` успевал что-то выбрать, и fallback срабатывал только в узких случаях: выключенная зависимость или output, которого нет в state, хотя остальные на месте. Ошибка охраняла apply, хотя на эту работу её никто не ставил.

## Какой try() опасен

Не каждый `try()` рядом с зависимостью — проблема. Прямая ссылка по-прежнему падает. Падает и `try()`, где зависимость стоит запасным вариантом, а не основным значением. Поменялась только форма из двух нижних строк:

| Выражение | vpc не применяли, 1.2 | vpc не применяли, 1.3 |
|---|---|---|
| `dependency.vpc.outputs.vpc_id` | падает | падает |
| `try(values.vpc_id, dependency.vpc.outputs.vpc_id)` | падает | падает (ошибка в обоих аргументах) |
| `try(dependency.vpc.outputs.vpc_id, "default")` | падает | `"default"` на apply |
| `lookup(dependency.vpc.outputs, "vpc_id", "default")` | падает | `"default"` на apply |

Есть ещё одно условие. Если тот же юнит где-то ещё читает ту же зависимость напрямую, эта прямая ссылка по-прежнему валит запуск, и строки с `try()` рядом защищены случайно. Под ударом зависимость, которую *везде* читают внутри `try`, `lookup` или `can` как основное значение.

## Что нашлось в живом каталоге

Перед тем как писать этот текст, я прогнал grep по инфраструктурному каталогу на Terragrunt, с которым работаю каждый день. Он закреплён на Terragrunt 1.1.6, так что ничего из этого ещё не случилось. Потому и смотреть стоит сейчас.

```bash
grep -rnE --include='*.hcl' '(try|lookup|can)\(\s*dependency\.' . \
  | grep -v -e .terragrunt-cache -e .terragrunt-stack
```

<div class="viz-label">один каталог до апгрейда</div>
<div class="card-grid">
<div class="viz-card accent-cyan"><span class="vc-name">76</span><span class="vc-note">блоков <code>dependency</code> на 320 HCL-файлов.</span><span class="vc-tag">охват</span></div>
<div class="viz-card accent-warn"><span class="vc-name">25</span><span class="vc-note">строк, где чтение зависимости сидит внутри <code>try</code>, <code>lookup</code> или <code>can</code>.</span><span class="vc-tag">grep</span></div>
<div class="viz-card accent-err"><span class="vc-name">3</span><span class="vc-note">зависимости (5 строк), которые читают <em>только</em> через fallback, без прямой ссылки рядом.</span><span class="vc-tag">под ударом</span></div>
</div>

20 из 25 находок безопасны: тот же юнит где-то ещё читает эту зависимость напрямую, а прямое чтение по-прежнему падает. Вторая безопасная форма из таблицы, где зависимость стоит запасным вариантом (`try(values.vpc_id, dependency.vpc.outputs.vpc_id)`, паттерн переопределения для автономного запуска), в каталоге тоже встречается часто, но этот regex её даже не ловит, и падает она в любом случае.

Оставшиеся пять строк читают три зависимости, и прямого чтения у них в юните нет. Две из этих строк выглядят так:

```hcl
namespace            = try(dependency.karpenter.outputs.namespace, "kube-system")
service_account_name = try(dependency.karpenter.outputs.service_account_name, "karpenter")
```

У блока `dependency "karpenter"` выше стоит `enabled = try(values.karpenter_enabled, true)` и комментарий, что на одном из классов кластеров Karpenter выключен. То есть у fallback есть работа: если Karpenter выключен, подставить разумные значения по умолчанию. В 1.3 то же выражение срабатывает и тогда, когда Karpenter включён, но ещё не применён. Например, кто-то применил этот юнит руками, или отфильтрованный запуск не взял юнит Karpenter. Строка та же, смысл появился второй, а diff пустой.

Правильный ли ответ `kube-system` во втором случае? Иногда да. Поменялось другое: `apply` больше не останавливается, чтобы спросить.

## Вторая ловушка: новый блок outputs

В том же релизе из эксперимента вышел блок `outputs`. В нём юнит сам объявляет свои outputs и моки, которые увидят зависимые юниты, пока он не применён. Для моков это место правда лучше, чем копировать `mock_outputs` в каждого потребителя. Но у него есть умолчание, про которое стоит знать:

```hcl
# vpc/terragrunt.hcl
outputs {
  mock_strategy {
    allowed_commands = ["validate", "plan"]
  }

  output "vpc_id" {
    mock_value = "vpc-mock-id"
  }
}
```

Без `allowed_commands` моки уходят всем командам, `apply` тоже. Тогда юнит, который читает `dependency.vpc.outputs.vpc_id` напрямую (та самая «безопасная» форма из таблицы), получит на apply `"vpc-mock-id"` вместо ошибки. В релиз-нотах это вторая плашка с предупреждением. С `allowed_commands = ["validate", "plan"]` apply зависимого юнита падает, пока у `vpc` не появятся настоящие outputs в state. Именно это и нужно.

В нашем каталоге блоков `outputs` пока нет, зато все 76 блоков `dependency` уже задают `mock_outputs_allowed_terraform_commands` без `apply` в списке. Эта привычка защищает прямые ссылки. Строкам с `try()` она не помогает: они мок не запрашивают, а получают пустой объект и берут fallback.

## Почему валидация это не поймает

Первое, что хочется добавить в CI, это `terragrunt hcl validate --outputs-mocked`: он показывает ссылки на outputs зависимостей, для которых нет мока. Я бы его добавил, но не ради этой истории. В документации прямо написано, что проверка пропускает ссылки внутри `try()` и `can()` и вообще не смотрит на `allowed_commands`. Соседняя проверка `--outputs` тоже пропускает `try()` и `can()` и не видит чтение через `lookup()`.

Получается, что ровно тот класс выражений, у которого в 1.3 поменялось поведение, оба валидатора обходят по замыслу. Это не баг валидаторов. `try()` означает «случай с пустым значением я обработал», и инструмент вам верит.

> Fallback в `try()` — это значение, которое вы согласились задеплоить.

## До апгрейда

<ul class="checklist">
<li>Прогнать grep выше и разложить находки на три кучки: зависимость стоит запасным вариантом, зависимость читается ещё и напрямую, зависимость читается только через fallback.</li>
<li>По третьей кучке задать себе один вопрос на строку: выкатил бы я этот fallback в прод осознанно? Если да, оставить и дописать комментарий. Если нет, сослаться на output напрямую.</li>
<li>Если прямая ссылка ломает <code>plan</code> на свежем окружении, добавить <code>mock_outputs</code> или блок <code>outputs</code> с ограничением <code>["validate", "plan"]</code>. Никогда не со списком, где есть <code>apply</code>.</li>
<li>В каждом новом блоке <code>outputs</code> явно прописывать <code>allowed_commands</code>.</li>
<li>Добавить <code>hcl validate --outputs-mocked</code> в CI ради того, что он проверяет, и оставить grep ради того, что он не проверяет.</li>
</ul>

## Сама фича всё равно правильная

Против самого изменения я ничего не имею. Ставить юнит после другого, ничего из него не читая, нужно на практике, а валить запуск из-за того, что зависимости нечего сказать, всегда было немного абсурдно. Пустой объект для пустого случая — честная модель.

Убирает она защиту, которую никто защитой не задумывал. Если ваша конфигурация была в безопасности, потому что ошибка срабатывала раньше, то в безопасности она была случайно, и в 1.3 эта случайность заканчивается. Я бы предпочёл узнать об этом из grep в декабре, а не из apply, который подставил `"default"` вместо ID VPC.

---

Прогоните grep по своему репозиторию с Terragrunt, пока 1.3 не вышел в финал. Если найдёте fallback, который не выкатили бы в прод, расскажите, что это было. Пишите в [LinkedIn](https://www.linkedin.com/in/dovnaralex).
