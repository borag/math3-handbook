---
title: Özet
source: content/S21-counting-and-probability/04-pascals-triangle/summary.md
source_hash: "4e9b2cda"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Bu bölümün başında toplamlarla sayı satırları oluşturduk: her satır 1 ile başlar ve 1 ile biter, diğer her sayı da üstündeki iki sayının toplamıdır. Bu satırlar binom katsayılarını içerir (@cor:pas-sums).
2. Pascal üçgeninde $\binom{n}{k}$, $n$. satırın $k$. yerinde bulunur. Satırlar ve yerler 0'dan başlar. Satırlar simetriktir ve $n$. satırın toplamı $2^n$'dir.
3. Pascal kuralı: $1 \le k \le n - 1$ için $\binom{n}{k} = \binom{n - 1}{k - 1} + \binom{n - 1}{k}$ (@thm:pas-rule). Bunu sayarak ispatlamak için bir nesneyi sabitleyin ve seçimleri bu nesneyi içerip içermemesine göre ayırın.
4. Bir kafes yolu her adımda sağa (R) ya da yukarı (U) gider. $(0, 0)$ noktasından $(a, b)$ noktasına giden yollar, $a$ tane R ve $b$ tane U harfinden oluşan dizgilerle eşleşir. Bu yüzden bunlardan $\binom{a + b}{a}$ tane vardır (@thm:pas-paths).
5. Bir noktaya giden yolların sayısı, solundaki noktaya giden yolların sayısı ile altındaki noktaya giden yolların sayısının toplamıdır. Yani yol sayılarından oluşan ızgara, döndürülmüş Pascal üçgenidir.
6. Hokey sopası özdeşliği: $\binom{k}{k} + \binom{k + 1}{k} + \dots + \binom{n}{k} = \binom{n + 1}{k + 1}$ (@thm:pas-hockey). $k = 1$ için $1 + 2 + \dots + n = \binom{n + 1}{2}$ eşitliğini verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\binom{n}{k}$ | Pascal üçgeninin $n$. satırındaki $k$. yerde bulunan sayı | @sec:pas-rows |
| $(a, b)$ | ızgaranın $x = a$ ve $y = b$ olan noktası | @sec:pas-paths |
