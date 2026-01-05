# Adaptive Rate Limiter

## Контекст

У тебя есть система, которая генерирует события (пакеты, запросы, команды). Нужно ограничить скорость их обработки, но с важными нюансами.

---

## Условие

Реализуй `RateLimiter`, который:

1. **Ограничивает скорость** — не более `rate` событий в секунду
2. **Сглаживает burst'ы** — если пришло 1000 событий разом, они должны выходить равномерно, а не все сразу
3. **Не копит "кредиты"** — если событий не было 10 секунд, нельзя потом мгновенно выпустить 10*rate событий
4. **Минимизирует latency** — если система недогружена, событие должно пройти сразу, без искусственной задержки
5. **Поддерживает динамическое изменение rate** — rate может меняться на лету

---

## Интерфейс

```c
typedef struct RateLimiter RateLimiter;

// Создать rate limiter
// rate — максимум событий в секунду
// max_burst — максимальный "кредит" который можно накопить (см. ниже)
RateLimiter* limiter_create(double rate, double max_burst);

// Попытаться отправить событие
// current_time — текущее время в секундах (double для точности)
// Возвращает:
//   >= 0: событие принято, значение = на сколько секунд его нужно задержать
//   -1: событие отклонено (превышен лимит)
double limiter_acquire(RateLimiter* l, double current_time);

// Изменить rate на лету
void limiter_set_rate(RateLimiter* l, double new_rate);

// Получить текущую статистику
typedef struct {
    uint64_t total_acquired;    // всего принято
    uint64_t total_rejected;    // всего отклонено
    double current_queue_delay; // текущая задержка в очереди
} LimiterStats;

LimiterStats limiter_stats(RateLimiter* l);

void limiter_destroy(RateLimiter* l);
```

---

## Ключевое поведение

### Сценарий 1: Недогруженная система

```
rate = 100 events/sec
max_burst = 10

t=0.000: acquire() → 0.0 (сразу, без задержки)
t=0.005: acquire() → 0.0 (сразу)
t=0.010: acquire() → 0.0 (сразу)
...
// Если события приходят реже чем 100/сек — все проходят мгновенно
```

### Сценарий 2: Burst

```
rate = 100 events/sec (= 1 событие каждые 10ms)
max_burst = 10

t=0.000: 50 событий приходят одновременно

acquire() → 0.00  (первое сразу)
acquire() → 0.01  (второе через 10ms)
acquire() → 0.02  (третье через 20ms)
...
acquire() → 0.09  (десятое через 90ms) — это max_burst
acquire() → -1    (одиннадцатое отклонено!)
...
acquire() → -1    (все остальные 40 отклонены)

// Burst сглажен до max_burst событий, остальные отклонены
```

### Сценарий 3: Не копить кредиты

```
rate = 100 events/sec
max_burst = 10

t=0.000: acquire() → 0.0
// Тишина 10 секунд...
t=10.000: 1000 событий приходят одновременно

// НЕПРАВИЛЬНО (наивный token bucket):
// "За 10 сек накопилось 1000 токенов, пропускаем все 1000!"

// ПРАВИЛЬНО:
// max_burst = 10, значит максимум 10 событий можно пропустить сразу
acquire() → 0.00
acquire() → 0.01
...
acquire() → 0.09
acquire() → -1  (отклонено)
```

### Сценарий 4: Изменение rate

```
rate = 100, max_burst = 10

t=0.000: события идут с rate ~80/sec — все проходят
t=5.000: limiter_set_rate(50)
t=5.001: события продолжают идти ~80/sec — часть отклоняется
         delay растёт, потом стабилизируется
```

---

## Ограничения

- `1 <= rate <= 10,000,000` (до 10M событий/сек)
- `1 <= max_burst <= 10,000`
- `current_time` монотонно возрастает
- `limiter_acquire()` может вызываться до 10^8 раз
- Решение должно работать за O(1) на каждый вызов

---

## Шаблон

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>

typedef struct {
    uint64_t total_acquired;
    uint64_t total_rejected;
    double current_queue_delay;
} LimiterStats;

typedef struct RateLimiter {
    // TODO
} RateLimiter;

RateLimiter* limiter_create(double rate, double max_burst) {
    // TODO
    return NULL;
}

double limiter_acquire(RateLimiter* l, double current_time) {
    // TODO
    return -1;
}

void limiter_set_rate(RateLimiter* l, double new_rate) {
    // TODO
}

LimiterStats limiter_stats(RateLimiter* l) {
    // TODO
    LimiterStats s = {0};
    return s;
}

void limiter_destroy(RateLimiter* l) {
    // TODO
}
```
