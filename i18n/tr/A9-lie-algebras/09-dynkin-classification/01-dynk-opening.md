---
title: "Dokuz diyagram"
source: content/A9-lie-algebras/09-dynkin-classification/01-dynk-opening.md
source_hash: "74cfc0b3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cevapla başlıyoruz ve onu ispatlamadan önce inceliyoruz.

## Liste

Tablo, @fig:dynk-opening içindeki her diyagram için kök sisteminin kök sayısını ve basit Lie cebirinin boyutunu verir.

| Tip | Koşul | Kök sayısı | Boyut | Cebir |
| --- | --- | --- | --- | --- |
| $A_n$ | $n \geq 1$ | $n(n + 1)$ | $n(n + 2)$ | $\mathfrak{sl}_{n+1}$ |
| $B_n$ | $n \geq 2$ | $2n^2$ | $n(2n + 1)$ | $\mathfrak{so}_{2n+1}$ |
| $C_n$ | $n \geq 3$ | $2n^2$ | $n(2n + 1)$ | $\mathfrak{sp}_{2n}$ |
| $D_n$ | $n \geq 4$ | $2n(n - 1)$ | $n(2n - 1)$ | $\mathfrak{so}_{2n}$ |
| $E_6$ | | $72$ | $78$ | $\mathfrak{e}_6$ |
| $E_7$ | | $126$ | $133$ | $\mathfrak{e}_7$ |
| $E_8$ | | $240$ | $248$ | $\mathfrak{e}_8$ |
| $F_4$ | | $48$ | $52$ | $\mathfrak{f}_4$ |
| $G_2$ | | $12$ | $14$ | $\mathfrak{g}_2$ |

İndis ranktır, yani diyagramın köşe sayısıdır. Her satırda boyut, rank ile kök sayısının toplamıdır. Bu, kök uzayı ayrışımıdır: her kök bir doğru verir ve maksimal toral alt cebirin boyutu $n$'dir. İlk dört satırın sayılarını Bölüm 7'de bulduk. Orada $G_2$, düzlemin son kök sistemiydi.

$n$ üzerindeki koşullar tekrarları önler. Bölüm 7'de $B_1$, $C_1$, $C_2$ ve $D_3$ adlarının da bir anlamı vardır, ama $B_1$ ve $C_1$, $A_1$'dir; $C_2$, $B_2$'dir ve $D_3$, $A_3$'tür. Bu durumlara Kısım 9.8'de geri döneriz.

## Bir diyagram nasıl okunur

Bir diyagramın her basit kök için bir köşesi vardır. İki köşe hiçbir çizgiyle birleştirilmemiştir, ya da tek bir çizgiyle, ya da ok taşıyan iki veya üç çizgiyle birleştirilmiştir. Diyagram, $c_{ij} = \langle\alpha_i, \alpha_j\rangle$ tam sayılarını şu kurala göre kodlar.

- $c_{ii} = 2$.
- $i$ ve $j$ köşeleri birleştirilmemişse $c_{ij} = c_{ji} = 0$'dır.
- Tek bir çizgiyle birleştirilmişlerse $c_{ij} = c_{ji} = -1$'dir.
- $i$'den $j$'ye giden bir ok taşıyan $m \geq 2$ çizgiyle birleştirilmişlerse $c_{ij} = -m$ ve $c_{ji} = -1$'dir.

Son durumda uzun olan kök $\alpha_i$'dir. Örneğin $G_2$'nin oku $2$'den $1$'e gider. Demek ki $c_{21} = -3$ ve $c_{12} = -1$'dir ve $\alpha_1$ kısadır. Bunlar @ex:rsys-g2-coordinates örneğindeki iki tam sayıdır.

::: example ex:dynk-read-f4 ($F_4$'ün matrisi)
$F_4$'ün diyagramı bir $1, 2, 3, 4$ zinciridir; $2$ ile $3$ arasında iki çizgi ve $2$'den $3$'e giden bir ok vardır. Kurala göre $c_{23} = -2$ ve $c_{32} = -1$'dir, öteki komşular ise $-1$ verir. Demek ki tam sayılar şu matrisi oluşturur:
$$ \begin{pmatrix} 2 & -1 & 0 & 0 \\ -1 & 2 & -2 & 0 \\ 0 & -1 & 2 & -1 \\ 0 & 0 & -1 & 2 \end{pmatrix} . $$
$\alpha_1$ ve $\alpha_2$ kökleri uzun, $\alpha_3$ ve $\alpha_4$ kökleri kısadır.
:::

## Sorular

Bazı çizgeler listede yoktur. Üçgen yoktur, dört komşusu olan köşe yoktur ve iki oku olan diyagram yoktur. Bir zincirin, kollarının uzunlukları $E_8$'inkiler olan bir dalı olabilir, ama bu biçimdeki bir sonraki daha büyük çizge listede yoktur. Demek ki iki soru vardır.

- Neden yalnızca bu dokuz tip ortaya çıkar?
- Neden bunların her biri, önce bir kök sistemi olarak, sonra bir Lie cebiri olarak ortaya çıkar?

Kısım 9.2-9.5 birinci soruyu cevaplar. Bunlar yalnızca, aralarında az sayıda açı mümkün olan vektörlerin geometrisini kullanır. Kısım 9.6 kök sistemlerini yazar. Kısım 9.7 ve 9.8 kök sistemlerinden cebirlere gider.

::: check chk:dynk-opening
1. $B_3$'ün diyagramı için $c_{ij}$ tam sayılarını yazın. Hangi basit kök kısadır?
2. Tablodaki üç tipin, boyutu $78$ olan bir cebiri vardır. Bunlar hangileridir?
3. Tablodaki hangi basit cebirlerin rankı tek sayıdır ve en çok $24$ kökü vardır?
:::
