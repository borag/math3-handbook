---
title: Özet
source: content/A15-finite-group-theory/11-cfsg-classification/summary.md
source_hash: "27ab94bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- *Sınıflandırma*: her sonlu basit grup asal mertebeli devirli bir gruptur, $n \ge 5$ olan bir alterne gruptur, Lie tipi bir gruptur ya da 26 sporadik gruptan biridir (@thm:cfsg-classification). Burada ifade edilir, ispatlanmaz.
- Mertebesi 1 000 000'dan küçük olan, değişmeli olmayan 56 basit grup vardır ve bunlar 55 farklı mertebe verir. Beşi sporadiktir (Kısım 11.1).
- *Bir nokta daha*: $G$, $k \ge 2$ olmak üzere $X$ üzerinde $k$ kat geçişli olsun ve $h$, $\infty$'u $x \in X$'e göndersin. $h^2 \in G$ ise, $h$, $G_x$'i normalliyorsa ve $gx \ne x$ olan en az bir $g \in G$ için $(gh)^3 \in G$ ise $\langle G, h \rangle$ $(k + 1)$ kat geçişlidir ve $G$, $\infty$'un sabitleyenidir (@lem:cfsg-extension).
- Beş Mathieu grubu basittir. $M_{11}$ ve $M_{12}$ kesin 4 kat ve kesin 5 kat geçişlidir. $M_{22}$, $M_{23}$ ve $M_{24}$, $\mathrm{PSL}_3(4)$'ten büyütülür (@thm:cfsg-mathieu).
- *Brauer ve Fowler*: $u$, sonlu bir $G$ basit grubunun bir involüsyonu ve $m = |C_G(u)|$ ise $|G| \le (m^2 - 1)!$'dir (@thm:cfsg-brauer-fowler). Demek ki bir $H$ grubu yalnızca sonlu sayıda sonlu basit grupta bir involüsyonun merkezleyenidir (@cor:cfsg-finitely-many).
- Birinci ispat grupları mertebeye, 2-ranka, bileşen tipine ve karakteristik 2 tipine göre ayırır (@def:cfsg-types). Son büyük durumu olan kuazi ince gruplar 2004'te kapatıldı. İkinci bir ispat ciltler hâlinde yayımlanmaktadır (Kısım 11.5).
- Yirmi sporadik grup, Monster'ın alt gruplarının bölüm gruplarıdır. Öbür altısı paryalardır (@thm:cfsg-sporadic-table).
- Her sonlu basit grubu iki eleman üretiyorsa sonlu bir grup ancak ve ancak herhangi iki elemanı çözülebilir bir grup üretiyorsa çözülebilirdir (@thm:cfsg-two-generated).
- Sınıflandırma Ore, McKay ve Frobenius sanılarının ve yükseklik sıfır sanısının ispatlarında kullanılır (Kısım 11.8).
- Sonlu bir basit grubun adını mertebesi verir; istisnalar $A_8$ ile $\mathrm{PSL}_3(4)$ ve $m \ge 3$ ve tek sayı olan $q$ için $\mathrm{P}\Omega_{2m+1}(q)$, $\mathrm{PSp}_{2m}(q)$ çiftleridir (@thm:cfsg-orders, @alg:cfsg-recognize).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $G^{+}$ | $G$'nin bir geçişli genişletmesi | @def:cfsg-transitive-extension |
| $\infty_1$, $\infty_2$, $\infty_3$ | iki zincirde eklenen noktalar | 11.3 |
| $M_9$, $M_{10}$ | küçük zincirin, mertebeleri 72 ve 720 olan ilk iki grubu | 11.3 |
| $M_{11}$, $M_{12}$, $M_{22}$, $M_{23}$, $M_{24}$ | Mathieu grupları | @thm:cfsg-mathieu |
| $t$, $m$ | $G$'nin involüsyonlarının sayısı ve bir $u$ involüsyonu için $C_G(u)$'nun mertebesi | 11.4 |
| $b(x)$ | $uv = x$ olan $(u, v)$ involüsyon ikililerinin sayısı | @lem:cfsg-pairs |
| $e(G)$ | $G$'nin bir 2-yerel alt grubundaki, tek sayı olan bir $p$ asalı için elemanter değişmeli bir $p$-grubunun en büyük rankı | 11.5 |
| $M$ | Monster | 11.6 |
