# Лабораторная работа №5. Хеш-функции и хеш-таблицы

## Задание 1. Хеш-таблица на основе метода цепочек

```python
def compute_hash(key, size):
    """Хеш-функция: целые числа -> key % size,
    строки -> полиномиальный хеш (схема Горнера, основание 31)."""
    if isinstance(key, int):
        return key % size
    if isinstance(key, str):
        h = 0
        for ch in key:
            h = (h * 31 + ord(ch)) % (2 ** 32)
        return h % size
    # для остальных типов используем строковое представление
    return compute_hash(str(key), size)
```

```python
class Node:
    """Узел односвязного списка внутри бакета."""

    def __init__(self, key, value, next_node=None):
        self.key = key
        self.value = value
        self.next = next_node


class ChainedHashTable:
    """Хеш-таблица, метод цепочек. Бакет = односвязный список."""

    MAX_LOAD = 0.75

    def __init__(self, size=8):
        self.size = size
        self.count = 0
        self.buckets = [None] * size

    def __len__(self):
        return self.count

    def load_factor(self):
        return self.count / self.size

    def put(self, key, value):
        """Вставка/обновление за O(1) в среднем."""
        idx = compute_hash(key, self.size)
        node = self.buckets[idx]
        while node:                       # ключ уже есть -> обновляем
            if node.key == key:
                node.value = value
                return
            node = node.next
        self.buckets[idx] = Node(key, value, self.buckets[idx])  # в начало цепочки
        self.count += 1
        if self.load_factor() > self.MAX_LOAD:
            self._rehash()

    def get(self, key, default=None):
        """Поиск: линейный проход по цепочке бакета."""
        node = self.buckets[compute_hash(key, self.size)]
        while node:
            if node.key == key:
                return node.value
            node = node.next
        return default

    def contains(self, key):
        node = self.buckets[compute_hash(key, self.size)]
        while node:
            if node.key == key:
                return True
            node = node.next
        return False

    def remove(self, key):
        """Удаление: True, если ключ был найден."""
        idx = compute_hash(key, self.size)
        node, prev = self.buckets[idx], None
        while node:
            if node.key == key:
                if prev:
                    prev.next = node.next
                else:
                    self.buckets[idx] = node.next
                self.count -= 1
                return True
            prev, node = node, node.next
        return False

    def _rehash(self):
        """Рехеширование: размер x2, все элементы пересчитываются."""
        old = self.buckets
        self.size *= 2
        self.buckets = [None] * self.size
        self.count = 0
        for head in old:
            node = head
            while node:
                self.put(node.key, node.value)
                node = node.next

    def __str__(self):
        lines = []
        for i, head in enumerate(self.buckets):
            items, node = [], head
            while node:
                items.append(f"{node.key}:{node.value}")
                node = node.next
            lines.append(f"[{i}] " + (" -> ".join(items) if items else "-"))
        return "\n".join(lines)
```

Результат:

```text
--- Метод цепочек ---
[0] 14:v14
[1] -
[2] -
[3] -
[4] -
[5] 33:v33 -> 5:v5 -> 19:v19
[6] -
[7] 7:v7
[8] -
[9] -
[10] -
[11] -
[12] 12:v12 -> 26:v26
[13] -
len = 7 | load factor = 0.50 | size = 14
get(19) = v19 | get(100) = None | contains(26) = True
remove(19) -> True | remove(100) -> False
после удаления: get(19) = None | len = 6
apple = 10 | banana = 2 | len = 8
```

## Задание 2. Хеш-таблица на основе открытой адресации

```python
class OpenAddressingHashTable:
    """Хеш-таблица, открытая адресация, линейное пробирование.
    Удаление реализовано через маркер-«надгробие» (tombstone)."""

    MAX_LOAD = 0.7
    _EMPTY = object()
    _DELETED = object()

    def __init__(self, size=8):
        self.size = size
        self.count = 0      # живые элементы
        self.used = 0       # живые + надгробия (влияет на заполненность)
        self.keys = [self._EMPTY] * size
        self.values = [None] * size

    def __len__(self):
        return self.count

    def load_factor(self):
        return self.used / self.size

    def _find_slot(self, key):
        """Индекс ключа или -1. Пробирование: (h + i) % size."""
        h = compute_hash(key, self.size)
        for i in range(self.size):
            idx = (h + i) % self.size
            if self.keys[idx] is self._EMPTY:      # цепочка пробирования оборвана
                return -1
            if self.keys[idx] is not self._DELETED and self.keys[idx] == key:
                return idx
        return -1

    def put(self, key, value):
        idx = self._find_slot(key)
        if idx != -1:                              # ключ уже есть -> обновляем
            self.values[idx] = value
            return
        if (self.used + 1) / self.size > self.MAX_LOAD:
            self._rehash()
        h = compute_hash(key, self.size)
        for i in range(self.size):
            idx = (h + i) % self.size
            if self.keys[idx] is self._EMPTY or self.keys[idx] is self._DELETED:
                if self.keys[idx] is self._EMPTY:
                    self.used += 1
                self.keys[idx], self.values[idx] = key, value
                self.count += 1
                return

    def get(self, key, default=None):
        idx = self._find_slot(key)
        return self.values[idx] if idx != -1 else default

    def contains(self, key):
        return self._find_slot(key) != -1

    def remove(self, key):
        idx = self._find_slot(key)
        if idx == -1:
            return False
        self.keys[idx] = self._DELETED             # не EMPTY, чтобы не разорвать цепочку
        self.values[idx] = None
        self.count -= 1
        return True

    def _rehash(self):
        """Рехеширование: размер x2, надгробия отбрасываются."""
        old_keys, old_values = self.keys, self.values
        self.size *= 2
        self.keys = [self._EMPTY] * self.size
        self.values = [None] * self.size
        self.count = self.used = 0
        for k, v in zip(old_keys, old_values):
            if k is not self._EMPTY and k is not self._DELETED:
                self.put(k, v)

    def __str__(self):
        out = []
        for i, k in enumerate(self.keys):
            if k is self._EMPTY:
                out.append(f"[{i}] -")
            elif k is self._DELETED:
                out.append(f"[{i}] <deleted>")
            else:
                out.append(f"[{i}] {k}:{self.values[i]}")
        return "\n".join(out)
```

Результат:

```text
--- Открытая адресация (линейное пробирование) ---
[0] 14:v14
[1] -
[2] -
[3] -
[4] -
[5] 19:v19
[6] 5:v5
[7] 7:v7
[8] 33:v33
[9] -
[10] -
[11] -
[12] 12:v12
[13] 26:v26
len = 7 | load factor = 0.50 | size = 14
get(19) = v19 | get(100) = None | contains(26) = True
remove(19) -> True | remove(100) -> False
после удаления: get(19) = None | len = 6
apple = 10 | banana = 2 | len = 8
```

## Задание 3. Блокчейн

```python
import hashlib
import json
import time


class Block:
    """Блок цепочки. Хеш зависит от всех полей, включая хеш предыдущего блока."""

    def __init__(self, index, data, prev_hash, timestamp=None):
        self.index = index
        self.timestamp = timestamp if timestamp is not None else time.time()
        self.data = data
        self.prev_hash = prev_hash
        self.nonce = 0
        self.hash = self.calculate_hash()

    def calculate_hash(self):
        payload = json.dumps(
            [self.index, self.timestamp, self.data, self.prev_hash, self.nonce],
            sort_keys=True, ensure_ascii=False)
        return hashlib.sha256(payload.encode("utf-8")).hexdigest()

    def mine(self, difficulty):
        """Proof-of-work: подбор nonce, чтобы хеш начинался с difficulty нулей."""
        prefix = "0" * difficulty
        while not self.hash.startswith(prefix):
            self.nonce += 1
            self.hash = self.calculate_hash()


class Blockchain:
    def __init__(self, difficulty=3):
        self.difficulty = difficulty
        genesis = Block(0, "Genesis block", "0" * 64, timestamp=0)
        genesis.mine(difficulty)
        self.chain = [genesis]

    def add_block(self, data):
        last = self.chain[-1]
        block = Block(last.index + 1, data, last.hash)
        block.mine(self.difficulty)
        self.chain.append(block)
        return block

    def is_valid(self):
        """Проверка целостности: пересчёт хеша каждого блока и связей между ними."""
        for i, block in enumerate(self.chain):
            if block.hash != block.calculate_hash():
                return False, i, "хеш блока не соответствует его содержимому"
            if not block.hash.startswith("0" * self.difficulty):
                return False, i, "нарушено условие proof-of-work"
            if i > 0 and block.prev_hash != self.chain[i - 1].hash:
                return False, i, "prev_hash не совпадает с хешем предыдущего блока"
        return True, None, "цепочка корректна"
```

Результат:

```text
--- Блокчейн ---
#0 nonce=2213   prev=0000000000... hash=000abd3df7f53f14... data='Genesis block'
#1 nonce=611    prev=000abd3df7... hash=0005be4eb7dd9a7e... data='Alice -> Bob: 10'
#2 nonce=1173   prev=0005be4eb7... hash=000367806855cb89... data='Bob -> Carol: 4'
#3 nonce=5549   prev=0003678068... hash=0000bbb00052c4fb... data='Carol -> Dave: 1'
Проверка исходной цепочки: (True, None, 'цепочка корректна')
После подмены данных в блоке 1: (False, 1, 'хеш блока не соответствует его содержимому')
После пересчёта хеша блока 1:   (False, 1, 'нарушено условие proof-of-work')
```

## Задание 4. Проверка пересечения двух массивов

```python
def arrays_intersect(a, b):
    """Задание 4. Есть ли общий элемент? O(n + m): множество + один проход."""
    seen = set(a)
    return any(x in seen for x in b)
```

Результат:

```text
4) пересечение:
   [1, 2, 3] & [4, 5, 3] -> True
   [1, 2] & [3, 4] -> False
   [] & [1] -> False
   [7, 7] & [7] -> True
```

## Задание 5. Проверка уникальности элементов в массиве

```python
def all_unique(arr):
    """Задание 5. Все ли элементы уникальны? O(n), ранний выход при повторе."""
    seen = set()
    for x in arr:
        if x in seen:
            return False
        seen.add(x)
    return True
```

Результат:

```text
5) уникальность:
   [1, 2, 3, 4] -> True
   [1, 2, 3, 1] -> False
   [] -> True
   ['a', 'b', 'a'] -> False
```

## Задание 6. Нахождение пар с заданной суммой

```python
from collections import Counter


def find_pairs_with_sum(arr, target):
    """Задание 6. Все различные пары значений (a, b), a <= b, a + b == target.
    O(n): счётчик значений + один проход по различным значениям."""
    cnt = Counter(arr)
    pairs = []
    for x in cnt:
        y = target - x
        if x < y and y in cnt:
            pairs.append((x, y))
        elif x == y and cnt[x] >= 2:       # пара из двух одинаковых чисел
            pairs.append((x, x))
    return sorted(pairs)
```

Результат:

```text
6) пары с суммой:
   [1, 2, 3, 4, 5, 6], target=7 -> [(1, 6), (2, 5), (3, 4)]
   [3, 3, 3], target=6 -> [(3, 3)]
   [-2, 2, 0, 5, 5], target=0 -> [(-2, 2)]
   [1, 2], target=10 -> []
   [5, 5, 2, 8, 2, 8], target=10 -> [(2, 8), (5, 5)]
```

## Задание 7. Проверка анаграмм

```python
def is_anagram(s1, s2):
    """Задание 7. Анаграммы ли строки? O(n): сравнение частот символов.
    Регистр и пробелы учитываются как обычные символы."""
    if len(s1) != len(s2):
        return False
    counts = {}
    for ch in s1:
        counts[ch] = counts.get(ch, 0) + 1
    for ch in s2:
        if counts.get(ch, 0) == 0:
            return False
        counts[ch] -= 1
    return True
```

Результат:

```text
7) анаграммы:
   'listen', 'silent' -> True
   'abc', 'abd' -> False
   'aab', 'abb' -> False
   '', '' -> True
   'Dormitory', 'dirty room' -> False
```
