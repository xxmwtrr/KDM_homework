# Додаткове завдання. Ізоморфізм ґраток та булеві алгебри

## Ідея розв'язання

Будь-яка скінченна булева алгебра з $n$ елементів ізоморфна булеану підмножин $k$-елементної множини, тому її діаграма Гассе має вигляд орієнтованого $k$-вимірного гіперкуба $Q_k$. Для такого графа виконуються умови:
- кількість вершин є степенем двійки: $n = 2^k$ ($k \ge 1$);
- кількість ребер дорівнює $m = k \cdot 2^{k-1}$.

**Алгоритм:**
1. Перевіряємо базові умови на $n$ та $m$.
2. Знаходимо єдиний найменший елемент $\bot$ (вершину з нульовим напівстепенем входу) і призначаємо йому бітову маску `0`. Його $k$ вихідних сусідів (атомів) отримують маски $2^0, 2^1, \dots, 2^{k-1}$.
3. За допомогою топологічного сортування обчислюємо маски для решти вершин: маска кожної вершини дорівнює побітовому `OR` масок усіх її безпосередніх попередників.
4. Перевіряємо, що всі $n$ вершин отримали унікальні маски від `0` до `n - 1`, а кожне ребро `u -> v` змінює рівно один нульовий біт маски `u` на одиницю.
5. Якщо всі перевірки пройдені, виводимо `YES` і відповідаємо на запити за $O(1)$ через побітові операції:
   - `SUP u v`: `mask[u] | mask[v]`
   - `INF u v`: `mask[u] & mask[v]`
   - `COMP u`: `(n - 1) ^ mask[u]`

Часова складність алгоритму: $O(n + m + q)$, пам'ять: $O(n + m)$.

## Код (Python 3)

    import sys
    from collections import deque


    def main():
        data = sys.stdin.read().split()
        if not data:
            return

        n = int(data[0])
        m = int(data[1])
        q = int(data[2])

        # Перевіряємо, чи n = 2^k і чи відповідає кількість ребер гіперкубу
        k = 0
        while (1 << k) < n:
            k += 1

        if k < 1 or (1 << k) != n or m != k * (n // 2):
            print("NO")
            return

        adj = [[] for _ in range(n)]
        in_deg = [0] * n
        idx = 3

        for _ in range(m):
            u = int(data[idx])
            v = int(data[idx + 1])
            idx += 2
            if u < 0 or u >= n or v < 0 or v >= n or u == v:
                print("NO")
                return
            adj[u].append(v)
            in_deg[v] += 1

        # Шукаємо найменший елемент (без вхідних ребер)
        zeros = [i for i in range(n) if in_deg[i] == 0]
        if len(zeros) != 1:
            print("NO")
            return

        bot = zeros[0]
        if len(adj[bot]) != k:
            print("NO")
            return

        # Призначаємо маску 0 найменшому елементу і степені двійки атомам
        mask = [-1] * n
        mask[bot] = 0
        rem_in = in_deg[:]
        queue = deque()

        for i, atom in enumerate(adj[bot]):
            if mask[atom] != -1 or in_deg[atom] != 1:
                print("NO")
                return
            mask[atom] = 1 << i
            rem_in[atom] = 0
            queue.append(atom)

        # Топологічним сортуванням обчислюємо маски для решти вершин
        visited = 1 + k
        while queue:
            u = queue.popleft()
            for v in adj[u]:
                if mask[v] == -1:
                    mask[v] = mask[u]
                else:
                    mask[v] |= mask[u]
                rem_in[v] -= 1
                if rem_in[v] == 0:
                    visited += 1
                    queue.append(v)

        if visited != n:
            print("NO")
            return

        # Перевіряємо бієктивність (усі маски від 0 до n - 1 мають бути унікальними)
        inv_mask = [-1] * n
        for u in range(n):
            mu = mask[u]
            if mu < 0 or mu >= n or inv_mask[mu] != -1:
                print("NO")
                return
            inv_mask[mu] = u

        # Перевіряємо структуру ребер гіперкуба
        full_mask = n - 1
        for u in range(n):
            mu = mask[u]
            seen_bits = 0
            for v in adj[u]:
                mv = mask[v]
                if (mv & mu) != mu:
                    print("NO")
                    return
                diff = mv ^ mu
                if diff == 0 or
