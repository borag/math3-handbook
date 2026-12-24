---
title: Özet
source: content/D3-graph-theory/11-strongly-regular/summary.md
source_hash: "5722c856"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Parametreleri $(n, k, a, c)$ olan bir güçlü düzenli çizge $k$-düzenlidir. Komşu köşelerin $a$ ortak komşusu, komşu olmayan köşelerin $c$ ortak komşusu vardır. Örnekler $C_5$, Petersen çizgesi $(10, 3, 0, 1)$, kale çizgeleri, $T(m)$, Clebsch çizgesi ve bunların hepsinin tümleyenleridir.
- Çift sayım $k(k - a - 1) = (n - k - 1)c$ eşitliğini verir.
- Tanım, $A^2 = kI + aA + c(J - I - A)$ matris denklemidir. Bağlantılı bir güçlü düzenli çizgenin tam üç özdeğeri vardır: bir kez $k$ ve $x^2 - (a - c)x - (k - c) = 0$ denkleminin $r$ ve $s$ kökleri. Bunların $f$ ve $g$ katlılıkları $1 + f + g = n$ ve $k + fr + gs = 0$ eşitliklerinden bulunur.
- $f$ ve $g$ tam sayı olduğundan, çizge ya bir konferans çizgesidir $(4c + 1, 2c, c - 1, c)$ ya da $r$ ve $s$ tam sayıdır. Krein koşulları ve mutlak sınır, daha fazla parametre kümesini eler.
- $p \equiv 1 \pmod 4$ olan bir asal $p$ için Paley çizgesi $P(p)$, $x - y$ sıfırdan farklı bir kare olduğunda $x$ ile $y$'yi birleştirir. Kendi tümleyenine izomorftur ve bir konferans çizgesidir.
- En büyük derecesi $k$ ve çapı 2 olan bir çizgenin en çok $k^2 + 1$ köşesi vardır. Moore çizgeleri bu sınıra ulaşır ve $(k^2 + 1, k, 0, 1)$ parametreleriyle güçlü düzenlidir. Hoffman ve Singleton'a göre $k \in \{2, 3, 7, 57\}$. $k = 3$ olan tek çizge Petersen çizgesidir.
- Dostluk teoremi: herhangi iki köşesinin tek bir ortak komşusu olan sonlu bir çizge bir yel değirmenidir. Merkez olmasaydı çizge $a = c = 1$ ile güçlü düzenli olurdu ve katlılıklar tam sayı olmazdı.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $T(m)$ | üçgensel çizge $T(m)$, tam çizge $K_m$'nin ayrıt çizgesi | @sec:srg-definition |
| $P(p)$ | $p \equiv 1 \pmod 4$ olan bir $p$ asalının Paley çizgesi $P(p)$ | @sec:srg-paley |
