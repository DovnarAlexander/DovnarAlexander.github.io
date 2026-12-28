---
title: "На state-бакете стоял prevent_destroy. Plan из старой ветки всё равно собрался его удалить"
date: 2026-12-28
slug: prevent-destroy-stale-branch
excerpt: "Почему PR из ветки, созданной до импорта backend, запланировал удалить state-бакет и KMS-ключ с prevent_destroy: локальное воспроизведение на OpenTofu и четыре защиты в CI и облаке."
tags: [OpenTofu, Terraform, IaC, PlatformEngineering, DevOps]
---

# На state-бакете стоял prevent_destroy. Plan из старой ветки всё равно собрался его удалить

18 декабря DNSimple рассказали, как переезжали с HCP Terraform на OpenTofu: больше 3 000 ресурсов во всех инфраструктурных репозиториях. Сам переезд описан подробно и читается хорошо, но этот пост про один абзац ближе к концу. Когда всё уже переехало, один pull request собрался удалить state-бакет, его KMS-ключ и identity раннера. На всех трёх стоял `prevent_destroy`. OpenTofu всё равно запланировал destroy и был прав.

Ничего не сломалось. Просто ветка была старше защиты. Я воспроизвёл это локально на OpenTofu 1.13.9 за несколько минут, весь вывод ниже взят из того прогона.

<details class="deck-details">
<summary><span class="deck-chevron">▸</span>Версия на 60 секунд: пролистай карусель<span class="deck-hint">9 слайдов · листай →</span></summary>
<div class="deck" data-deck>
<div class="deck-track">
<section class="deck-slide"><span class="ds-kicker">OpenTofu · инцидент</span><h3 class="ds-title">prevent_destroy стоял. Plan всё равно написал destroy.</h3><p class="ds-body">Старая ветка, общий state и защита, которая живёт в конфиге.</p></section>
<section class="deck-slide ds-err"><span class="ds-kicker">Что случилось</span><h3 class="ds-title">Ветка оказалась старше защиты</h3><p class="ds-body">В main backend взяли под управление. Старая ветка этих блоков не видела, и её plan решил, что их удалили.</p></section>
<section class="deck-slide ds-warn"><span class="ds-kicker">main и ветка</span><h3 class="ds-title">Один state, два конфига</h3><p class="ds-body">В main у бакета есть <code>prevent_destroy = true</code>. В ветке блока resource нет совсем.</p></section>
<section class="deck-slide ds-err"><span class="ds-kicker">Настоящий вывод</span><h3 class="ds-title">2 to destroy</h3><p class="ds-body"><code>because terraform_data.state_bucket is not in configuration</code>. Ни ошибки, ни предупреждения.</p></section>
<section class="deck-slide ds-cyan"><span class="ds-kicker">Модель</span><h3 class="ds-title">Ветка против state, а не против main</h3><p class="ds-body">Plan сравнивает видимый ему конфиг с тем, что лежит в state. Main в этом сравнении не участвует.</p></section>
<section class="deck-slide ds-warn"><span class="ds-kicker">Одобренный PR</span><h3 class="ds-title">Сохранённый plan устарел. Новый: 2 to destroy.</h3><p class="ds-body">Старый plan-файл OpenTofu не примет. Пайплайн, который строит plan заново перед apply, получит destroy.</p></section>
<section class="deck-slide ds-cyan"><span class="ds-kicker">Четыре защиты</span><h3 class="ds-title">Rebase, гейт, запрет, отдельный state</h3><p class="ds-body">Свежий plan перед apply, CI падает на неожиданных удалениях, запрет в облаке, backend в своём state.</p></section>
<section class="deck-slide ds-ok"><span class="ds-tag">вывод</span><h3 class="ds-title">Защита в конфиге не видит ветку, где этого конфига нет</h3><p class="ds-body">prevent_destroy бережёт ресурс от твоего кода, но не от кода, который о ресурсе не слышал.</p></section>
<section class="deck-slide"><span class="ds-kicker">Твой ход</span><h3 class="ds-title">Что запускает твой apply?</h3><p class="ds-body">Plan, который кто-то одобрил, или свежий plan из ветки после rebase?</p></section>
</div>
</div>
</details>

## Что случилось в DNSimple

Пост у них аккуратный, поэтому перескажу только то, что нужно здесь. Сначала backend создали руками: S3-бакет под state, KMS-ключ, которым шифруется state, и identity, под которой работает раннер. Когда переехал их AWS-репозиторий, все три ресурса импортировали туда и повесили на них `prevent_destroy`. Изменение прошло через обычный pull request и попало в тот же state, с которым сравнивают plan все остальные PR этого репозитория.

А дальше помешали два других pull request.

<div class="viz-label">два PR, один общий state</div>
<div class="timeline">
<div class="tl-step"><span class="tl-text">Фича-ветку создают от <b>main</b>. Backend пока никто не управляет.</span></div>
<div class="tl-step tl-warn"><span class="tl-text"><b>PR с backend</b> вливают. Бакет, ключ и identity раннера попадают в state, на каждом <b>prevent_destroy</b>.</span></div>
<div class="tl-step tl-crash"><span class="tl-text">Для старой ветки строят plan. Блоков для этих ресурсов в её конфиге нет, и plan <b>удаляет все три</b>.</span></div>
<div class="tl-step tl-crash"><span class="tl-text">Второй PR <b>одобрили раньше</b>, по plan, снятому до импорта. Если построить plan заново, он удалит их тоже.</span></div>
</div>

Теперь у них правило: после миграции каждый открытый pull request делает rebase на `main` и получает новый plan, а любой destroy, которого никто не ждал, означает стоп. Ещё они сверяют apply в `main` с тем plan, который прошёл ревью. О том, что что-то реально удалилось, в посте не сказано.

## Почему prevent_destroy промолчал

`prevent_destroy` — это аргумент lifecycle внутри блока resource. OpenTofu смотрит на него, когда plan собирается удалить объект, у которого есть блок с этим флагом. В документации Terraform ограничение сформулировано прямо: аргумент должен быть в конфигурации, и правило «doesn't prevent Terraform from destroying a resource if you remove its configuration».

С точки зрения старой ветки конфигурацию как раз убрали. Хотя её там никогда и не было. Вот стенд, на котором я это воспроизвёл: `terraform_data` вместо бакета и ключа, чтобы не трогать облачный аккаунт. Три рабочие директории смотрят в один локальный state-файл.

```hcl
# main/main.tf: after the backend PR merged
resource "terraform_data" "app" {
  input = "app-v1"
}

resource "terraform_data" "state_bucket" {
  input = "tofu-state-prod"
  lifecycle {
    prevent_destroy = true
  }
}

resource "terraform_data" "state_kms_key" {
  input = "alias/tofu-state"
  lifecycle {
    prevent_destroy = true
  }
}
```

```hcl
# stale-branch/main.tf: cut before the backend PR
# The only change in this PR:
resource "terraform_data" "app" {
  input = "app-v2"
}
```

В `main` защита работает ровно как обещано. Просим destroy, и plan отказывается:

```text
$ tofu plan -destroy

Error: Resource instance cannot be destroyed

  on main.tf line 19:
  19: resource "terraform_data" "state_kms_key" {

Resource instance terraform_data.state_kms_key has prevent_destroy set, but
the plan calls for it to be destroyed.
```

Теперь ветка, под ней тот же state:

```text
$ tofu plan -out=tfplan

  # terraform_data.app will be updated in-place
  ~ resource "terraform_data" "app" {
      ~ input  = "app-v1" -> "app-v2"
    }

  # terraform_data.state_bucket will be destroyed
  # (because terraform_data.state_bucket is not in configuration)
  - resource "terraform_data" "state_bucket" {

  # terraform_data.state_kms_key will be destroyed
  # (because terraform_data.state_kms_key is not in configuration)
  - resource "terraform_data" "state_kms_key" {

Plan: 0 to add, 1 to change, 2 to destroy.
```

Ни ошибки, ни предупреждения, exit code 0. Для верности я применил этот plan-файл в песочнице: `Apply complete! Resources: 0 added, 1 changed, 2 destroyed.` То же изменение в одну строку, но после rebase на `main`, даёт `Plan: 0 to add, 1 to change, 0 to destroy.`

## Модель: plan сравнивает ветку со state

Из код-ревью мы выносим привычку думать, что PR — это diff против `main`. Ревьюер видит, что ветка поменяла относительно целевой, а всё, чего ветка не касалась, его не касается. Plan устроен по-другому.

<div class="viz-label">что мы думаем и что делает plan</div>
<div class="card-grid">
<div class="viz-card accent-warn"><span class="vc-name">Как кажется на ревью</span><span class="vc-note">Ветка меняет один ресурс. Всё остальное в <em>main</em> к этому PR не относится.</span><span class="vc-tag">git diff</span></div>
<div class="viz-card accent-err"><span class="vc-name">Что делает plan</span><span class="vc-note">Каждый объект в <em>state</em>, для которого в конфиге ветки нет блока, идёт под удаление. Main никто не спрашивает.</span><span class="vc-tag">config vs state</span></div>
</div>

State двигается вперёд с каждым apply, а ветка стоит на месте. Чем дольше она живёт, тем больше в state объектов, о которых её конфиг не знает, и каждый из них появляется в её plan как удаление.

> Защита, которая живёт в конфиге, не спасёт ресурс от ветки, где этого конфига никогда не было.

Обычно это шум, который ловят глазами: кто-то на прошлой неделе добавил ресурс, plan пишет «1 to destroy», ревьюер спрашивает почему. Опасно становится, когда новые ресурсы из тех, о которых ревьюер не думает, и backend как раз такой. Никто, читая изменение в приложении, не ждёт там строчки про state-бакет.

## Одобренный plan — вторая ловушка

Второй PR у DNSimple мне кажется даже интереснее. Его одобрили, и plan выглядел нормально, потому что его сняли до того, как ресурсы backend попали в state. Этот порядок событий я тоже воспроизвёл: построил и сохранил plan для PR, потом применил изменение с backend в `main`, потом попробовал применить одобренный plan.

```text
# approved earlier
$ tofu plan -out=approved.tfplan
Plan: 0 to add, 1 to change, 0 to destroy.

# backend PR applied on main, then:
$ tofu apply approved.tfplan

Error: Saved plan is stale

The given plan file can no longer be applied because the state was changed by
another operation after the plan was created.

$ tofu plan
  # terraform_data.state_bucket will be destroyed
  # (because terraform_data.state_bucket is not in configuration)
  # terraform_data.state_kms_key will be destroyed
  # (because terraform_data.state_kms_key is not in configuration)
Plan: 0 to add, 1 to change, 2 to destroy.
```

С сохранённым файлом OpenTofu поступает правильно: state поменялся, plan отклонён. Опасность в пайплайне вокруг. Если CI строит plan заново перед apply (а так делают многие: plan-файлы протухают или не передаются между джобами), то одобрение относится к plan, которого больше нет. Ревьюер одобрил «1 to change», а apply выполнит «2 to destroy».

## Четыре защиты, от самой дешёвой

Ни одна из них не новость. Инцидент показывает другое: одной мало, потому что каждая закрывает дыру, которую оставляют остальные.

| Защита | Что ловит | Где живёт |
|---|---|---|
| Rebase и новый plan перед apply | саму устаревшую ветку | CI, до джобы apply |
| Падение на неожиданных delete в JSON-плане | любой destroy, о котором никто не просил | CI, после plan |
| Запрет удаления на стороне облака | всё, что проскочило мимо первых двух | bucket policy, SCP, key policy |
| Backend в отдельном state | PR приложений вообще не видят ресурсы backend | структура репозитория |

**Проверка на rebase.** Самая дешёвая защита: не применять ничего из ветки, которая отстаёт от `main`. На устаревшей ветке этот кусок выходит с кодом 1:

```bash
if ! git merge-base --is-ancestor origin/main HEAD; then
  echo "branch is behind origin/main: rebase and plan again"
  exit 1
fi
```

**Гейт на удаления.** Вывод plan пишут для людей, JSON-план — для CI. Любой список действий, где есть `delete` (замена — это `delete` плюс `create`), останавливает джобу, пока человек не скажет, что так и задумано:

```bash
tofu show -json tfplan \
  | jq -r '.resource_changes[]
      | select(.change.actions | index("delete"))
      | .address' > deletes.txt
if [ -s deletes.txt ]; then
  echo "plan deletes:"; cat deletes.txt; exit 1
fi
```

На устаревшей ветке из примера выше он печатает оба адреса и выходит с кодом 1. В настоящем пайплайне стоит добавить allowlist или label, который ревьюер ставит осознанно, чтобы запланированные удаления всё-таки проходили.

**Запрет в облаке.** `prevent_destroy` существует только внутри инструмента. Запрет на стороне облака работает при любой ветке, любом инструменте и любом человеке, который дёргает API. В AWS это statement в bucket policy, который запрещает `s3:DeleteBucket` всем, кроме break-glass-роли, плюс SCP или key policy с запретом `kms:ScheduleKeyDeletion` для ключа от state.

```json
{
  "Sid": "DenyStateBucketDelete",
  "Effect": "Deny",
  "Principal": "*",
  "Action": "s3:DeleteBucket",
  "Resource": "arn:aws:s3:::<state-bucket>",
  "Condition": {
    "ArnNotEquals": {
      "aws:PrincipalArn": "arn:aws:iam::<account-id>:role/<break-glass>"
    }
  }
}
```

**Отдельный state для backend.** Структурное решение: ресурсы, которые хранят state, живут в своём root-модуле со своим state, применяются редко и узким кругом людей. Тогда PR приложений просто не могут запланировать им destroy: этих объектов нет в state, с которым они сравниваются.

## Что AWS остановил бы, а что нет

Тут стоит быть точным, потому что «удалил бы бакет» — не вся картина. В AWS-провайдере удаление непустого S3-бакета падает, если не стоит `force_destroy`, а бакет с версионированием под state пустым не бывает. Так что сам бакет вполне мог пережить apply.

У KMS-ключа и identity раннера такого тормоза нет. KMS-ключ удаляется не сразу: сначала идёт период ожидания от 7 до 30 дней. Но ключом в статусе pending deletion нельзя ни шифровать, ни расшифровывать, а у DNSimple именно этим ключом state шифруется ещё до того, как уйдёт с раннера. Если в том же apply раннер теряет свою identity, то и plan с исправлением запустить будет нечем: он не сможет авторизоваться. Удаление ключа можно отменить, роль пересоздать руками, но такой вечер не нужен никому.

## Коротко

`prevent_destroy` — хорошая защита. В посте про `destroy = false` я назвал её громкой, и она громкая, пока блок есть в той ветке, для которой строят plan. Plan сравнивает ветку со state, а state уходит вперёд, пока ветки стоят. Пусть CI делает rebase и новый plan перед apply, падает на удалениях, которых никто не ждал, пусть в облаке стоит запрет для тех немногих ресурсов, которые терять нельзя, а backend живёт отдельно от state, который трогают PR приложений.

Ваш пайплайн применяет plan, который кто-то одобрил, или свежий, из ветки после rebase? Интересно, как с этим живут другие, особенно если plan-файлы протухают между джобами.

Источник: [DNSimple, «Migrating from HCP Terraform to OpenTofu: What We Learned»](https://blog.dnsimple.com/2026/12/hcp-terraform-to-opentofu-migration/), 18 декабря 2026.
