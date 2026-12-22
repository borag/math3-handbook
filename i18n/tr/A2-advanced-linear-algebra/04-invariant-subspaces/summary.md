---
title: Özet
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/summary.md
source_hash: "30b179b1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $V_1 + \dots + V_k$ alt uzay toplamı, bu toplamdaki her vektör tek bir biçimde ayrışıyorsa direkttir. Beş test denktir: tek biçimde ayrışma, sıfırın yalnızca $0 + \dots + 0$ olarak ayrışması, her $V_j$'nin kendinden öncekilerin toplamıyla yalnızca $0$'da kesişmesi, boyutların toplanması ve tabanlar uç uca eklenince bir taban elde edilmesi (@thm:inv-direct-sum-many). İkişerli kesişimler yeterli değildir.
- Uzayların dış direkt toplamı, $(v_1, \dots, v_k)$ listelerinin uzayıdır. Alt uzayların direkt toplamı onun bir kopyasıdır.
- Sonlu boyutlu bir uzayın her alt uzayının bir tümleyeni vardır ve genel olarak birçok tümleyeni vardır (@thm:inv-complement-exists).
- $P^2 = P$ olan bir operatöre izdüşüm denir. İzdüşümler, tümleyen alt uzay çiftleriyle eşleşir: $V = \operatorname{im} P \oplus \ker P$ ve $I - P$, $\operatorname{im} P$ boyunca $\ker P$ üzerine izdüşümdür (@thm:inv-projection-correspondence). $F^n$ içinde $P = M \operatorname{diag}(I, 0) M^{-1}$ olur ve $U$ ile $W$'nin tabanları $M$ içindedir. $\mathbb{R}^n$ üzerindeki bir izdüşüm, ancak ve ancak $P^{\mathsf T} = P$ ise ortogonaldir.
- Bir $U$ alt uzayı, $T$ onu kendi içine gönderiyorsa $T$ altında değişmezdir. Çekirdekler, görüntüler ve özuzaylar değişmezdir ve değişmez doğrular özvektörlerin doğrularıdır. $v, Tv, T^2 v, \dots$ vektörlerinin gerdiği alt uzay, $v$'yi içeren en küçük değişmez alt uzaydır.
- Değişmez bir alt uzay, $\begin{bmatrix} A & B \\ 0 & D \end{bmatrix}$ biçiminde bir blok üst üçgen matris verir. Burada $A$, $T|_U$ kısıtlamasının matrisi, $D$ ise $T/U$ bölüm operatörünün matrisidir. İki değişmez tümleyen, blok köşegen bir matris verir. Karakteristik polinom $\chi_{T|_U} \chi_{T/U}$ olur.
- Bir operatör, ancak ve ancak karakteristik polinomu parçalanıyorsa üçgenleştirilebilirdir; dolayısıyla $\mathbb{C}$ üzerinde her operatör üçgenleştirilebilirdir (@thm:inv-triangularization). Köşegende özdeğerler bulunur. Deflasyon üçgen biçimi her seferinde bir özvektörle hesaplar. Gerçek bir operatörün $1$ ya da $2$ boyutlu bir değişmez alt uzayı vardır.
- Değişmeli operatörler birbirlerinin çekirdeklerini, görüntülerini ve özuzaylarını korur. $\mathbb{C}$ üzerinde ortak bir özvektörleri ve ortak bir üçgen tabanları vardır. Değişmeli köşegenleştirilebilir operatörlerin de özvektörlerden oluşan ortak bir tabanı vardır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $V_1 \oplus \dots \oplus V_k$ | birkaç uzayın iç ya da dış direkt toplamı | @sec:inv-direct-sums |
| $T\rvert_U$ | bir operatörün değişmez bir alt uzaya kısıtlaması | @sec:inv-invariant |
| $T/U$ | $T$'nin $V/U$ bölüm uzayı üzerinde verdiği operatör | @sec:inv-block-triangular |
