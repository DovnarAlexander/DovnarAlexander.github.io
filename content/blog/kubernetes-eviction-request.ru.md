---
title: "PodDisruptionBudget — это счётчик. В Kubernetes 1.38 появился протокол"
date: 2026-12-21
slug: kubernetes-eviction-request
excerpt: "EvictionRequest из Kubernetes 1.38 даёт владельцу pod'а слово перед eviction, но на живом кластере видно подвох: responder отработал, а PDB на одну реплику всё равно не пустил evictor."
tags: [Kubernetes, PlatformEngineering, SRE, DevOps, CloudNative]
---

# PodDisruptionBudget — это счётчик. В Kubernetes 1.38 появился протокол

Любой drain ноды задаёт вашим workload'ам один и тот же вопрос, и вопрос этот не тот. Он спрашивает, сколько pod'ов приложения можно погасить одновременно. И никогда не спрашивает, не занят ли чем-то конкретный pod.

В Kubernetes 1.38, который вышел 16 декабря 2026 года, появился первый API, где pod может ответить: `EvictionRequest`, alpha, за feature gate `EvictionRequestAPI`. Я поднял кластер на 1.38, прогнал сценарий от начала до конца и нашёл одно поведение, про которое в release notes ничего нет. Заодно проверил, кто эти запросы сегодня вообще отправляет. Коротко: никто.

<details class="deck-details">
<summary><span class="deck-chevron">▸</span>Версия на 60 секунд: пролистайте дек<span class="deck-hint">9 слайдов · листайте →</span></summary>
<div class="deck" data-deck>
<div class="deck-track">
<section class="deck-slide"><span class="ds-kicker">Kubernetes 1.38 · alpha</span><h3 class="ds-title">PDB умеет считать. Сказать «подожди» он не умеет.</h3><p class="ds-body">EvictionRequest — первый API, в котором у pod'а есть право голоса перед eviction.</p></section>
<section class="deck-slide ds-err"><span class="ds-kicker">Сейчас</span><h3 class="ds-title">PDB смотрит на одно число</h3><p class="ds-body">Больше нуля: pod останавливается, даже на середине переноса шарда. Ноль: drain повторяет попытки, пока кто-нибудь не удалит PDB.</p></section>
<section class="deck-slide ds-warn"><span class="ds-kicker">Надежда против контракта</span><h3 class="ds-title">Ждём таймер, а не работу</h3><p class="ds-body"><code>preStop</code> со sleep угадывает. <code>evictionResponders</code> ждёт ответа, и с heartbeat.</p></section>
<section class="deck-slide ds-warn"><span class="ds-kicker">Костыли</span><h3 class="ds-title">Чего они ждут на самом деле</h3><p class="ds-body">Таймер, человека, админа в два часа ночи. Запишите: это ваш будущий responder.</p></section>
<section class="deck-slide ds-cyan"><span class="ds-kicker">Новый контракт</span><h3 class="ds-title">Запрос → responder'ы → evictor</h3><p class="ds-body">Responder'ы работают по одному, по priority. Встроенный evictor с priority 100 идёт последним и проходит через PDB.</p></section>
<section class="deck-slide ds-cyan"><span class="ds-kicker">Цифры</span><h3 class="ds-title">20 min · 10 · 100</h3><p class="ds-body">Дедлайн heartbeat, максимум responder'ов на pod, priority встроенного evictor'а.</p></section>
<section class="deck-slide ds-err"><span class="ds-kicker">Трезвый взгляд</span><h3 class="ds-title">Кто спрашивает в 1.38?</h3><p class="ds-body"><code>kubectl drain</code>: нет. Karpenter: issue #3597, backlog. Ваш собственный контроллер: да.</p></section>
<section class="deck-slide ds-ok"><span class="ds-tag">вывод</span><h3 class="ds-title">Сколько, но не когда</h3><p class="ds-body">PDB говорит кластеру «сколько». «Когда» он не говорил никому и никогда.</p></section>
<section class="deck-slide"><span class="ds-kicker">Ваша очередь</span><h3 class="ds-title">Чего ждёт ваш preStop со sleep?</h3><p class="ds-body">Запишите. Это и есть responder, который вы напишете.</p></section>
</div>
</div>
</details>

## Что на самом деле знает PDB

PodDisruptionBudget — это число и селектор. `minAvailable: 2` или `maxUnavailable: 1` на набор лейблов, из которых disruption controller считает `disruptionsAllowed`. Когда кто-то дёргает eviction subresource (`kubectl drain`, consolidation в Karpenter, апгрейд managed node group), API server смотрит на это число и либо отпускает pod, либо возвращает 429.

На этом контракт заканчивается. Чем занят отдельный pod, PDB понятия не имеет. Реплику, которая простаивает, он не отличит от реплики, которая на середине передачи шарда соседу. KEP нового API перечисляет последствия без обиняков: приложение с одной репликой либо терпит простой на каждом drain, либо ставит `minAvailable: 1` и блокирует обслуживание нод. А приложение под HPA не может выразить «при высокой нагрузке выселяйте спокойно, при одной реплике нельзя».

<div class="viz-label">что может сказать каждая сторона</div>
<div class="card-grid">
<div class="viz-card accent-cyan"><span class="vc-name">PodDisruptionBudget</span><span class="vc-note">«Одновременно может лежать не больше <em>N</em>». Проверяется в момент eviction и сразу забывается.</span><span class="vc-tag">счётчик</span></div>
<div class="viz-card accent-ok"><span class="vc-name">EvictionRequest</span><span class="vc-note">«Кто-то хочет убрать этот pod». Responder'ы pod'а по очереди успевают сделать своё, отчитаться о прогрессе и закончить, прежде чем что-то выселят.</span><span class="vc-tag">протокол</span></div>
</div>

## Костыли, которые мы строили вместо этого

PDB умеет только считать, поэтому у большинства команд со stateful-нагрузкой в Kubernetes живёт какая-то версия одних и тех же трёх трюков.

| Костыль | Чего он ждёт на самом деле | Чем платим |
|---|---|---|
| `preStop` с `sleep 120` | фиксированный таймер, а не окончание работы | pod всё равно умирает, когда кончается grace period |
| `karpenter.sh/do-not-disrupt: "true"` | человека, который снимет аннотацию | нода сама никогда не дренится |
| PDB с `maxUnavailable: 0` | админа, обычно ночью | drain висит, пока кто-нибудь не удалит PDB |

Каждый из них берёт реальное требование («дай шарду доехать») и впихивает его во что-то, что контроллер может посчитать, а таймер может отсчитать. Пару месяцев назад я писал, как [Karpenter превратил balloon-pod'ы в объект `CapacityBuffer`](https://alex-dovnar.in/blog/karpenter-capacity-buffer/) (статья на английском). Тут та же история: костыль превращается в API.

## Новый контракт

API живёт в новой группе `lifecycle.k8s.io/v1alpha1`, в ней два kind'а. `EvictionRequest` создаёт тот, кому нужно убрать pod. `Eviction` создаёт и ведёт новый `evictionrequest-controller` в kube-controller-manager: один объект на target, сколько бы requester'ов ни попросило.

<div class="viz-label">кто что делает</div>
<div class="flow">
<div class="flow-step" style="--fs-accent: var(--color-cyan)"><span class="fs-probe">EvictionRequest</span><span class="fs-role">requester говорит: хочу убрать этот pod</span></div>
<div class="flow-arrow">→</div>
<div class="flow-step" style="--fs-accent: var(--color-warn)"><span class="fs-probe">Responders</span><span class="fs-role">по одному, от высшего priority, с heartbeat</span></div>
<div class="flow-arrow">→</div>
<div class="flow-step" style="--fs-accent: var(--color-ok)"><span class="fs-probe">evictor · 100</span><span class="fs-role">обычный API eviction, с учётом PDB</span></div>
</div>

Свои responder'ы pod объявляет в новом поле. Вот Deployment, на котором я тестировал:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shard-0
spec:
  replicas: 1
  selector:
    matchLabels: {app: shard-0}
  template:
    metadata:
      labels: {app: shard-0}
    spec:
      evictionResponders:
        - name: db-operator.example.com/migrate
          priority: 10000
      containers:
        - name: app
          image: registry.k8s.io/pause:3.10
```

Правила для этого поля, прямо из API-документации, которая идёт с 1.38:

- Имена — это ключи с доменным префиксом. `*.k8s.io` и `*.kubernetes.io` зарезервированы.
- Priority от 0 до 100000. Контроллер, который управляет pod'ом, должен регистрироваться на 10000, чтобы остальные могли встать до или после него. Диапазон от 0 до 999 зарезервирован под responder'ы `*.k8s.io`.
- Не больше 10 responder'ов на pod.
- Поле задаётся при создании, дальше оно immutable. Для pod'ов в PodGroup не поддерживается.

На практике это всплывает сразу. Я попробовал поднять priority у работающего pod'а и получил стандартный отказ на апдейт:

```text
The Pod "shard-0-7fdccdb78b-6rl9c" is invalid: spec: Forbidden: pod updates may not change fields other than `spec.containers[*].image`,`spec.initContainers[*].image`,`spec.activeDeadlineSeconds`,`spec.tolerations` (only additions to existing tolerations),...
```

Так что responder'ы прописываются в pod template или подставляются mutating webhook'ом на admission. Прицепить responder к pod'у, у которого уже проблемы, не получится.

Со стороны requester'а всё коротко. Указываются и имя, и UID, чтобы пересозданный pod с тем же именем случайно не попал под раздачу:

```yaml
apiVersion: lifecycle.k8s.io/v1alpha1
kind: EvictionRequest
metadata:
  name: maintenance-shard-0
spec:
  target:
    pod:
      name: shard-0-7fdccdb78b-6rl9c
      uid: afb4511f-5978-4751-a7f6-3b381fd0a999
  requester: maintenance.example.com/node-drain
  intent: Eviction
```

`intent: Withdrawn` (или удаление объекта) отзывает запрос. Когда отозвали все requester'ы, eviction отменяется, и активный responder должен остановиться.

## Что вышло, когда я это запустил

Образа kind под 1.38 пока нет, поэтому я собрал его из релизных tarball'ов (`kind build node-image --type release v1.38.0`) и поднял кластер из двух нод с включённым гейтом и alpha-группой:

```yaml
featureGates:
  EvictionRequestAPI: true
runtimeConfig:
  "lifecycle.k8s.io/v1alpha1": "true"
```

Нагрузка: Deployment выше на одну реплику плюс PDB с `minAvailable: 1`. Хрестоматийный случай «блокирует любой drain», и `kubectl drain` честно простоял на нём до таймаута. Потом я создал `EvictionRequest` и посмотрел, как его подхватил контроллер:

```text
$ kubectl get evictions
NAME                             TARGET                     TARGET TYPE   STATUS        ACTIVE RESPONDER                        RESPONDER STATUS   RESPONDER EXPECTED FINISH   REQUESTERS                           AGE
pod-1-shard-0-7fdccdb78b-6rl9c   shard-0-7fdccdb78b-6rl9c   Pod           Progressing   db-operator.example.com/migrate (1/2)   Started (5s ago)   <unknown>                   maintenance.example.com/node-drain   5s
```

Обратите внимание на `(1/2)`. Я объявил одного responder'а, а второго контроллер дописал сам: встроенный evictor с priority 100.

```yaml
targetResponders:
- name: db-operator.example.com/migrate
  priority: 10000
  state: Active
- name: imperative-eviction.k8s.io/evictor
  priority: 100
  state: Inactive
```

Дальше я сыграл оператора: heartbeat с сообщением о прогрессе, потом `completionTime` с «shard moved», оба через status subresource у Eviction. Контроллер пометил моего responder'а как `Completed` и передал ход evictor'у. Evictor вызвал eviction API и с разбегу упёрся в PDB:

```text
message: '"shard-0-7fdccdb78b-6rl9c" pod deletion via the /eviction subresource
  failed (attempts=3): Cannot evict pod as it would violate the pod''s disruption
  budget.'
```

<div class="viz-label">прогон по шагам</div>
<div class="timeline">
<div class="tl-step"><span class="tl-text">Создан <code>EvictionRequest</code>. Контроллер создаёт <b>Eviction</b> и активирует моего responder'а.</span></div>
<div class="tl-step"><span class="tl-text">Responder шлёт <b>heartbeat</b>, потом отчитывается о <b>завершении</b>: шард переехал.</span></div>
<div class="tl-step tl-warn"><span class="tl-text">Становится активным встроенный <b>evictor</b> и вызывает обычный eviction API.</span></div>
<div class="tl-step tl-crash"><span class="tl-text">PDB на одну реплику говорит <b>нет</b>. Evictor повторяет попытки с backoff. Pod остаётся на месте.</span></div>
<div class="tl-step"><span class="tl-text">Я удаляю pod руками вместо оператора. Оба объекта переходят в <b>TargetEvicted (PodTerminal)</b>.</span></div>
</div>

Вот этого в release notes и нет. Закончить свою часть не значит выселить pod. Если responder отвечает за приложение и знает, что данные переехали, удалять pod ему придётся самому. В KEP так прямо и написано: responder, который лучше PDB понимает доступность приложения, может пропустить eviction и сразу сделать delete. Evictor — это запасной путь через PDB, и PDB на одну реплику ему всё равно откажет.

> PDB говорит кластеру «сколько». «Когда» он не говорил никому и никогда.

## Кто на самом деле шлёт эти запросы в 1.38

| Кто выселяет | Создаёт `EvictionRequest` сегодня? | Источник |
|---|---|---|
| `kubectl drain` (1.38) | Нет, по-прежнему вызывает `pods/<name>/eviction` | в `k8s.io/kubectl/pkg/drain` на `v1.38.0` ни одного упоминания |
| Karpenter | Нет | issue #3597 «Integrate with the upstream EvictionRequest API», открыт, в backlog, пока API не выйдет из alpha |
| Ваш собственный контроллер | Да, если гейт включён | API выше |

Поддержку в Deployment, автоскейлинге и descheduling KEP на этом этапе прямо записывает в non-goals. Выходит, что в 1.38 протокол есть, контроллер его соблюдает, а из стандартного набора инструментов на нём не говорит никто. Включать гейт в проде сегодня бессмысленно, если вы заодно не пишете requester.

И есть ещё одна цена, о которой лучше знать заранее. Responder, который перестал слать heartbeat, держит управление 20 минут, и только потом контроллер помечает его `Interrupted` и идёт дальше. В этом и смысл дизайна: никакой зависший оператор не удержит ноду навсегда. Но это и до 20 минут на каждого замолчавшего responder'а, которых у вашего drain раньше не было.

## Что сделать до беты

Не включать. Провести инвентаризацию, потому что потом именно она займёт больше всего времени.

<ul class="checklist">
<li>Выпишите все пути, которыми в ваших кластерах выселяются pod'ы: апгрейды node group, consolidation, drift и expiry в Karpenter, cluster-autoscaler, descheduler, ваши собственные скрипты.</li>
<li>Найдите PDB, которые прямо сейчас разрешают ноль disruption. Каждый из них — drain, который зависнет.</li>
<li>Найдите pod'ы с <code>karpenter.sh/do-not-disrupt</code> и контейнеры с хуком <code>preStop</code>.</li>
<li>Для каждой находки напишите одну фразу: чего это на самом деле ждёт? Эта фраза и есть responder, который вы когда-нибудь напишете.</li>
</ul>

Запросы для второго и третьего пунктов:

```bash
# PDBs that block every eviction right now
kubectl get pdb -A -o json | jq -r '.items[]
  | select(.status.disruptionsAllowed == 0)
  | "\(.metadata.namespace)/\(.metadata.name)"'

# Pods that opted out of Karpenter disruption
kubectl get pods -A -o json | jq -r '.items[]
  | select(.metadata.annotations["karpenter.sh/do-not-disrupt"] == "true")
  | "\(.metadata.namespace)/\(.metadata.name)"'

# Pods with a preStop hook in any container
kubectl get pods -A -o json | jq -r '.items[]
  | select(any(.spec.containers[]; .lifecycle.preStop != null))
  | "\(.metadata.namespace)/\(.metadata.name)"'
```

Если хочется потрогать сам API, хватит kind-кластера, собранного из релизных tarball'ов. Alpha для того и выпускают, чтобы её ломали, пока дизайн ещё открыт для фидбэка.

---

Чего на самом деле ждёт ваш `preStop` со sleep? Особенно жду самых странных ответов. Пишите в [LinkedIn](https://www.linkedin.com/in/dovnaralex).
