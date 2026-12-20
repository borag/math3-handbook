---
title: Testin cevapları
source: content/A4-rings/99-back/01-a4-answers.md
source_hash: "1dc83445"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Hazır mısınız?

Bunlar, kitabın başındaki @sec:a4-are-you-ready testinin cevaplarıdır. Her cevaptan sonra parantez, o beceriyi öğreten A3, A2 ya da F1 kısmının adını verir. Bir soruyu kaçırdıysanız o kısmı okuyun, sonra soruyu yeniden çözün.

1. $\varphi(m + n)$, $4m + 4n$'nin sınıfıdır. Bu da $4m$ ve $4n$'nin sınıflarının toplamıdır, dolayısıyla $\varphi$ bir homomorfizmadır. $4n$'nin sınıfı ancak ve ancak 12, $4n$'yi bölüyorsa, yani 3, $n$'yi bölüyorsa $0$'dır. Demek ki çekirdek $3\mathbb{Z}$'dir. Görüntü $\{0, 4, 8\}$'dir. (A3, Kısım 3.1.)
2. Yan kümeler $\{0, 4, 8\}$, $\{1, 5, 9\}$, $\{2, 6, 10\}$ ve $\{3, 7, 11\}$'dir. Bölüm grubunun dört elemanı vardır ve $1$'in yan kümesi onu üretir. Bu yüzden grup 4 mertebeli devirli bir gruptur, $\mathbb{Z}/4$'e izomorftur. (A3, Kısım 3.4.)
3. $\det : \mathrm{GL}_2(\mathbb{R}) \to \mathbb{R}^\times$ determinantı bir homomorfizmadır, çünkü $\det(AB) = \det A \det B$. Dönüşüm örtendir: köşegen elemanları $t$ ve $1$ olan matrisin determinantı $t$'dir. Çekirdeği $\mathrm{SL}_2(\mathbb{R})$'dir. Birinci izomorfizma teoremi $\mathrm{GL}_2(\mathbb{R})/\mathrm{SL}_2(\mathbb{R}) \cong \mathbb{R}^\times$ sonucunu verir. (A3, Kısım 3.5.)
4. $U(15) = \{1, 2, 4, 7, 8, 11, 13, 14\}$. 1 elemanının mertebesi 1'dir. 4, 11 ve 14 elemanlarının mertebesi 2'dir, çünkü $4^2 = 16$, $11^2 = 121$ ve $14^2 = 196$ sayıları 15 modülünde $1$'e denktir. 2, 7, 8 ve 13 elemanlarının mertebesi 4'tür: örneğin $2^2 = 4$ ve $2^4 = 16 \equiv 1$. (A3, Kısım 1.3 ve 1.6.)
5. $72 = 2^3 \cdot 3^2$. Mertebesi 8 olan üç, mertebesi 9 olan iki değişmeli grup vardır, dolayısıyla altı grup vardır: $\mathbb{Z}/72$, $\mathbb{Z}/2 \times \mathbb{Z}/36$, $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/18$, $\mathbb{Z}/3 \times \mathbb{Z}/24$, $\mathbb{Z}/6 \times \mathbb{Z}/12$ ve $\mathbb{Z}/2 \times \mathbb{Z}/6 \times \mathbb{Z}/6$. (A3, Kısım 8.4 ve 8.5.)
6. Elemanların en büyük ortak böleni 2'dir ve $\det A = 16 - 24 = -8$. Dolayısıyla Smith biçimi, köşegen elemanları 2 ve 4 olan köşegen matristir, çünkü $2 \cdot 4 = 8$. Grup, 8 mertebeli $\mathbb{Z}/2 \times \mathbb{Z}/4$'tür. (A3, Kısım 8.3 ve 8.4.)
7. $3 \cdot 5 = 15 = 2 \cdot 7 + 1$, bu yüzden 3'ün tersi 5'tir. $\mathbb{Z}/6$ içinde $2 \cdot 3 = 0$. Bir $b$ için $2b = 1$ olsaydı $3 = 3 \cdot 2b = 0 \cdot b = 0$ olurdu, bu ise yanlıştır. Demek ki 2'nin tersi yoktur ve $\mathbb{Z}/6$ bir cisim değildir. (A2, Kısım 1.1.)
8. Yan kümeler $W$'ye paralel doğrulardır, yani $y = x + c$ doğrularıdır. $(x, y) \mapsto y - x$ dönüşümü doğrusaldır, $\mathbb{R}$'ye örtendir ve çekirdeği $W$'dir. Birinci izomorfizma teoremi $\mathbb{R}^2/W \cong \mathbb{R}$ sonucunu verir, dolayısıyla bölüm uzayının boyutu 1'dir. (A2, Kısım 2.2 ve 2.3.)
9. $x^4 + 1 = (x^2 - x)(x^2 + x + 1) + (x + 1)$, bu yüzden bölüm $x^2 - x$, kalan $x + 1$'dir. Sonra $x^3 - 1 = x(x^2 - 1) + (x - 1)$ ve $x^2 - 1 = (x + 1)(x - 1)$ olduğundan $d = x - 1$. İlk adım $x - 1 = (x^3 - 1) \cdot 1 + (x^2 - 1) \cdot (-x)$ eşitliğini verir, yani $u = 1$ ve $v = -x$. (A2, Kısım 5.1.)
10. $A - xI$ üst üçgen matristir ve köşegen elemanları $2 - x$'tir, bu yüzden karakteristik polinom $(x - 2)^3$'tür. $N = A - 2I$ matrisi sıfır değildir ve $N^2 = 0$. Dolayısıyla minimal polinom $(x - 2)^2$'dir. (A2, Kısım 5.3 ve 5.4.)
11. Değişmez çarpanlar $x - 2$ ve $(x - 2)^2 = x^2 - 4x + 4$'tür. Bunların çarpımı karakteristik polinomdur ve sonuncusu minimal polinomdur. Rasyonel kanonik biçimin köşegeninde $[2]$ ve $\begin{bmatrix} 0 & -4 \\ 1 & 4 \end{bmatrix}$ blokları bulunur. Jordan biçiminde, ikisi de 2 özdeğeri için olmak üzere, boyutu 2 olan bir blok ve boyutu 1 olan bir blok vardır. (A2, Kısım 6.4, 7.4 ve 7.5.)
12. $391 = 1 \cdot 299 + 92$, $299 = 3 \cdot 92 + 23$ ve $92 = 4 \cdot 23$, bu yüzden $d = 23$. Geriye doğru yerine koyma, $23 = 299 - 3 \cdot 92 = 299 - 3(391 - 299) = 4 \cdot 299 - 3 \cdot 391$ sonucunu verir. Yani $u = -3$ ve $v = 4$. (F1, Kısım 8.4 ve 8.5.)
13. $p$, $a \cdot a$'yı böler, bu yüzden Öklid lemması gereğince $p$, $a$'yı böler ya da $p$, $a$'yı böler. İki durumda da $p$, $a$'yı böler. (F1, Kısım 9.1.)
14. İlk iki denklik $x \equiv 5 \pmod{12}$ sonucunu verir. Sonra $5 + 12k \equiv 3 \pmod 5$ denkliği $2k \equiv 3$ sonucunu verir, dolayısıyla $k \equiv 4 \pmod 5$ ve $x = 53$. Çin kalan teoremi gereğince çözümler, $x \equiv 53 \pmod{60}$ olan tam sayılardır. (F1, Kısım 9.6.)
15. $ab = ba$, bu yüzden $\sim$ yansıyandır. $ad = bc$ ise $cb = da$ olur, dolayısıyla $\sim$ simetriktir. $ad = bc$ ve $cf = de$ olsun. O zaman $adf = bcf = bde$ olur, yani $d(af - be) = 0$. $d \ne 0$ olduğundan $af = be$ ve $\sim$ geçişkendir. (F1, Kısım 6.3.)
