---
title: Asal sayılar için sertifikalar
source: content/D12-algorithms/11-np-reductions/08-npc-link-pratt.md
source_hash: "d1b1dbe7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bağlantı: asal sayılar için sertifikalar {#sec:npc-pratt-link link=T1}

Bu kısım bölümü T1'e bağlar ve kitabın geri kalanı ona dayanmaz. Bileşik sayılar, sertifikası bir bölen olmak üzere NP içindedir, bu yüzden asal sayılar coNP içindedir. V. R. Pratt 1975'te asal sayıların NP içinde de olduğunu gösterdi [@pratt1975]. Onun sertifikası bir [[primitive-root|ilkel kök]] (@def:ord-primitive-root) ve Lucas testini (@thm:prt-lucas) kullanır: $p - 1$ sayısını bölen her asal $q$ için $a^{p-1} \equiv 1 \pmod p$ ve $a^{(p-1)/q} \not\equiv 1 \pmod p$ ise $p$ asaldır.

Test, $p - 1$ sayısının asal $q$ çarpanlarını gerektirir ve bir doğrulayıcı bunların asal olduğuna güvenemez. Bu yüzden sertifika, her $q$ sayısının asal olduğunu da aynı yolla ispatlar. Tek sayı olan bir $p$ asalı için bir Pratt sertifikası şunlardan oluşur:

- $1 < a < p$ olan, $p$ modülünde bir ilkel kök olan bir $a$ sayısı;
- $p - 1 = q_1^{e_1} \cdots q_r^{e_r}$ çarpanlara ayrılışı;
- tek sayı olan her $q_i$ için bir Pratt sertifikası.

Asal 2 için sertifika gerekmez. Doğrulayıcı çarpanlara ayrılışı çarpma ile kontrol eder, Lucas testinin denkliklerini hızlı üs alma ile kontrol eder ve $q_i$ sertifikaları için kendini çağırır. Örneğin $97 - 1 = 2^5 \cdot 3$ ve $a = 5$ işe yarar: $5^{48} \equiv -1$ ve $5^{32} \equiv 35 \pmod{97}$ olur, ikisi de 1 değildir. $q = 3$ için sertifika $a = 2$'dir; burada $3 - 1 = 2$ ve $2^1 \not\equiv 1 \pmod 3$ olur.

Her asal $p$ için böyle bir sertifika vardır, çünkü her asalın bir ilkel kökü vardır (@thm:ord-primitive-p). Sertifika kısadır. $C(p)$, $p$'nin kendisi dahil, $p$'nin sertifikasında bulunan ve tek sayı olan asalların sayısı olsun. O zaman $C(3) = 1 \le \log_2 3$ olur. $p$'den küçük ve tek sayı olan $q_i$ asalları için $C(q) \le \log_2 q$ ise, çarpım tek sayı olan $q_i$'ler üzerinden alındığında $q_1 \cdots q_r \le (p - 1)/2$ olduğundan,
$$
C(p) \le 1 + \sum_i \log_2 q_i \le 1 + \log_2 \frac{p - 1}{2} < \log_2 p .
$$
Her $q$ düğümü $a$ sayısını, $q_i$ asallarını ve üslerini tutar, bu toplam $O(\log q)$ bit eder. Böylece sertifika $O((\log p)^2)$ bittir ve doğrulayıcı her düğümde $O(\log p)$ üs alma yapar, bu da $\log p$'ye göre polinom zamandır. Demek ki asal sayılar $\mathrm{NP} \cap \mathrm{coNP}$ içindedir. @sec:npc-conp kısmındaki, asal sayıların P içinde olduğu sonucu yaklaşık 30 yıl sonra geldi [@agrawal2004]. Mathlib, Lucas testini `lucas_primality` olarak ispatlar.
