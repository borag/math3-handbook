---
title: "İndüksiyonla karakter tabloları"
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/05-indr-tables.md
source_hash: "9a8b26d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğrusal karakterleri bulmak kolaydır: $G/[G, G]$ değişmeli bölüm grubundan gelirler (@prop:rgal-linear-abelianization). Derecesi daha büyük olan karakterler daha zordur. Bir alt gruptan indüksiyon, derecesi $[G : H]\psi(1)$ olan karakterler verir ve normları, bunların indirgenemez olmaktan ne kadar uzak olduğunu söyler. Bu kısım bu yolla dört tablo kurar.

## $A_4$ alterne grubu

$A_4$ grubunun $1$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$ ve $(1\ 3\ 2)$ elemanlarının dört sınıfı vardır; büyüklükleri $1, 3, 4, 4$'tür. $(1\ 2\ 3)$ ve $(1\ 3\ 2)$ $3$-devirleri $A_4$'te eşlenik değildir: $(1\ 2\ 3)$'ün $A_4$'teki merkezleyeni, onun ürettiği alt gruptur, bu yüzden sınıfının $12/3 = 4$ elemanı vardır. Çift transpozisyonların $V_4$ alt grubu normaldir ve $A_4/V_4 \cong C_3$ bölüm grubunu $(1\ 2\ 3)$'ün görüntüsü üretir. Demek ki $A_4$'ün üç doğrusal karakteri vardır: $1$, $\lambda$ ve $\bar\lambda$; burada $\lambda(1\ 2\ 3) = \omega$ ve $V_4$ üzerinde $\lambda = 1$'dir.

@thm:chor-basis gereğince $A_4$'ün dört indirgenemez karakteri vardır ve @cor:chor-sum-squares gereğince dördüncüsünün $d$ derecesi için $12 = 3 + d^2$, dolayısıyla $d = 3$ olur. İndüksiyon onu bulur. $\mu$, $V_4$'ün $(1\ 2)(3\ 4)$'te $\mu = 1$, $(1\ 3)(2\ 4)$ ve $(1\ 4)(2\ 3)$'te $\mu = -1$ olan doğrusal karakteri olsun. $\psi = \operatorname{Ind}_{V_4}^{A_4}\mu$ olsun. $(1\ 2)(3\ 4)$'ün sınıfı üç çift transpozisyonun kümesidir ve $V_4$'ün içindedir. @thm:indr-induced-character gereğince
$$ \psi(1) = 3, \qquad \psi((1\ 2)(3\ 4)) = \tfrac{12}{4 \cdot 3}(1 - 1 - 1) = -1, $$
ve $3$-devirlerde $\psi = 0$'dır. O zaman $\langle \psi, \psi \rangle = \frac{1}{12}(9 + 3) = 1$ olur, dolayısıyla $\psi$ indirgenemezdir.

| sınıf | $1$ | $(1\ 2)(3\ 4)$ | $(1\ 2\ 3)$ | $(1\ 3\ 2)$ |
|---|---|---|---|---|
| büyüklük | $1$ | $3$ | $4$ | $4$ |
| $1$ | $1$ | $1$ | $1$ | $1$ |
| $\lambda$ | $1$ | $1$ | $\omega$ | $\omega^2$ |
| $\bar\lambda$ | $1$ | $1$ | $\omega^2$ | $\omega$ |
| $\psi$ | $3$ | $-1$ | $0$ | $0$ |

$A_4$ grubu $\{1, 2, 3, 4\}$ üzerinde iki kat geçişlidir, çünkü $4$'ün sabitleyeni olan $A_3$, $\{1, 2, 3\}$ üzerinde geçişlidir. Permütasyon karakteri $4, 0, 1, 1$'dir ve @thm:indr-doubly-transitive gereğince $\pi - 1 = \psi$ olur. Aynı karakter iki yolla ortaya çıkar.

## $A_4$'ten $S_4$'e

$S_4$'ün beş indirgenemez karakterini $A_4$'e kısıtlayın. İki doğrusal karakterin kısıtlaması $1$'dir. $\chi_2 = 2, 0, 2, -1, 0$ karakterinin kısıtlaması $2, 2, -1, -1$, yani $\lambda + \bar\lambda$'dır. $\chi_3$ ve $\chi_3' = \operatorname{sgn} \cdot \chi_3$ karakterleri çift permütasyonlarda aynı değerleri alır ve ikisinin de kısıtlaması $\psi$'dir. @fig:indr-s4-a4 bu kısıtlamaları çizer. Karşılıklılık onları aşağıdan okur:
$$ \operatorname{Ind}1 = 1 + \operatorname{sgn}, \qquad \operatorname{Ind}\lambda = \operatorname{Ind}\bar\lambda = \chi_2, \qquad \operatorname{Ind}\psi = \chi_3 + \chi_3'. $$

::: figure fig:indr-s4-a4 {fig=a8-indr-s4-a4 width=0.9}
$S_4$'ün (üstte) ve $A_4$'ün (altta) indirgenemez karakterleri; bir kısıtlamanın her indirgenemez bileşeni için bir ayrıt vardır. Her katlılık $1$'dir. $\lambda$ ve $\bar\lambda$ karakterleri yalnızca $\chi_2$'ye bağlıdır; $\psi$ ise derecesi $3$ olan her iki karaktere bağlıdır.
:::

Ok öteki yönde de işler. $A_4$'ün tablosunu bildiğimizi, $S_4$'ünkini bilmediğimizi varsayalım. Sınıf formülü $\operatorname{Ind}\lambda$'yı $S_4$'ün sınıfları üzerinde verir. $(1\ 2\ 3)$'ün $S_4$'teki sınıfının $8$ elemanı vardır ve hepsi $A_4$'tedir: dördünde $\lambda = \omega$, dördünde $\lambda = \omega^2$'dir. Demek ki
$$ \operatorname{Ind}\lambda((1\ 2\ 3)) = \tfrac{24}{12 \cdot 8}(4\omega + 4\omega^2) = -1, \qquad \operatorname{Ind}\lambda = 2, 0, 2, -1, 0. $$
Normu $\frac{1}{24}(4 + 3 \cdot 4 + 8) = 1$'dir, dolayısıyla indirgenemezdir. Aynı yolla $\operatorname{Ind}\psi = 6, 0, -2, 0, 0$'ın normu $\frac{1}{24}(36 + 3 \cdot 4) = 2$'dir. Bu, iki indirgenemez karakterin toplamıdır ve bütün derecelerin karelerinin toplamı, ikisinin de derecesinin $3$ olmasını zorunlu kılar. Bunlardan biri, noktalar üzerindeki etkinin $\pi - 1 = \chi_3$ karakteridir, öteki ise $\operatorname{Ind}\psi - \chi_3$'tür. $\operatorname{Ind}1 = 1 + \operatorname{sgn}$ ile birlikte, $A_4$'ten indüksiyon $S_4$'ün bütün tablosunu verir.

## Değişmeli alt gruplar

::: proposition prop:indr-abelian-subgroup (Dereceler ve değişmeli alt gruplar) {lean="none: the proof needs Frobenius reciprocity for representations and a linear constituent of the restriction to A, which is left to a later pass"}
$A$, $G$'nin değişmeli bir alt grubu olsun. O zaman her $\chi \in \operatorname{Irr}(G)$ için $\chi(1) \le [G : A]$ olur.
:::

::: proof
@cor:indr-constituent gereğince bir $\lambda \in \operatorname{Irr}(A)$ için $\chi$, $\operatorname{Ind}_A^G\lambda$'nın bir indirgenemez bileşenidir. @thm:rgal-abelian-degree-one gereğince $\lambda(1) = 1$'dir. Demek ki $\chi(1) \le [G : A]$ olur.
:::

Demek ki indeksi $2$ olan değişmeli bir alt grubu bulunan bir grubun indirgenemez karakterlerinin dereceleri yalnızca $1$ ve $2$ olabilir. Bu, dihedral grupları ve $Q_8$'i kapsar. Sınır çoğu zaman en iyi sınırdan uzaktır: $A_5$'te en büyük değişmeli alt grupların mertebesi $5$'tir ve $12$ sınırı, en büyük derece olan $5$'ten çok daha büyüktür.

## Dihedral gruplar

$D_n = \langle r, s \rangle$, $r^n = s^2 = 1$ ve $srs^{-1} = r^{-1}$ olan, mertebesi $2n$ olan grup ve $\zeta = e^{2\pi i/n}$ olsun. Dönmeler, indeksi $2$ olan $C_n = \langle r \rangle$ devirli alt grubunu oluşturur; bunun doğrusal karakterleri $k = 0, \dots, n - 1$ için $\lambda_k(r^j) = \zeta^{jk}$'dir. $r^j$'nin $D_n$'deki sınıfı $\{r^j, r^{-j}\}$'dir ve sınıf formülü, $r^j = r^{-j}$ iken de, $\operatorname{Ind}\lambda_k(r^j) = \zeta^{jk} + \zeta^{-jk}$ verir. Yansımalarda $\operatorname{Ind}\lambda_k = 0$'dır. Demek ki $\operatorname{Res}\operatorname{Ind}\lambda_k = \lambda_k + \lambda_{-k}$ olur ve karşılıklılık gereğince $\langle \operatorname{Ind}\lambda_k, \operatorname{Ind}\lambda_k \rangle = \langle \lambda_k, \lambda_k + \lambda_{-k} \rangle$'dır. Bu, $2k \not\equiv 0 \pmod n$ iken $1$, değilse $2$'dir. Değerler $\operatorname{Ind}\lambda_k = \operatorname{Ind}\lambda_{-k}$ olduğunu da gösterir. $n$ tek sayı ise $k = 1, \dots, (n - 1)/2$ değerleri, derecesi $2$ olan $(n - 1)/2$ indirgenemez karakter verir. Karşılıklılık gereğince $1 \le k < l \le (n - 1)/2$ için $\langle \operatorname{Ind}\lambda_k, \operatorname{Ind}\lambda_l \rangle = \langle \lambda_k, \lambda_l + \lambda_{-l} \rangle = 0$ olur, dolayısıyla bu karakterler birbirinden farklıdır. İki doğrusal karakterle birlikte $2 + 4 \cdot \frac{n - 1}{2} = 2n$ olur. Demek ki bu, listenin tamamıdır. @exr:indr-dihedral, $n$'nin çift sayı olduğu durumu ele alır.

## Mertebesi 20 olan grup

$F_{20}$, $\mathbb{Z}/5$'in $a \ne 0$ olan $x \mapsto ax + b$ dönüşümlerinin grubu olsun. $x \mapsto x + b$ ötelemeleri bir $T \cong C_5$ normal alt grubu oluşturur; $a$ ise bir $F_{20}/T \cong (\mathbb{Z}/5)^{\times}$ izomorfizması verir. Bu, $2$'nin ürettiği, mertebesi $4$ olan devirli bir gruptur. @fig:indr-f20 beş nokta üzerinde etki eden iki elemanı gösterir.

::: figure fig:indr-f20 {fig=a8-indr-f20 width=0.85}
$F_{20}$ grubunun, bir beşgen olarak çizilmiş $\mathbb{Z}/5$'in noktaları üzerindeki etkisi. Solda: $x \mapsto x + 1$ ötelemesi beşgeni döndürür ve hiçbir noktayı sabit bırakmaz. Sağda: $x \mapsto 2x$ dönüşümü $0$'ı sabit bırakır ve öteki noktaları $1 \to 2 \to 4 \to 3 \to 1$ devriyle yerinden oynatır.
:::

Sınıflar eşlemeyle bulunur. $x \mapsto x + b$'yi $x \mapsto cx$ ile eşlemek $x \mapsto x + cb$ verir, dolayısıyla aşikâr olmayan dört öteleme tek bir sınıf oluşturur. $a \ne 1$ olan bir $x \mapsto ax + b$ dönüşümü $b/(1 - a)$ noktasını sabit bırakır ve bir öteleme aracılığıyla $x \mapsto ax$'e eşleniktir. Demek ki her $a \ne 1$ için beş $x \mapsto ax + b$ dönüşümü tek bir sınıf oluşturur. Bu, beş sınıf verir: $\{1\}$, $4$ öteleme ve $x \mapsto 4x$, $x \mapsto 2x$ ve $x \mapsto 3x$'in, her birinin büyüklüğü $5$ olan sınıfları.

$F_{20}/T \cong C_4$'ten gelen dört doğrusal karakter vardır. $a = 2^{\ell}$ yazın. O zaman $k = 0, 1, 2, 3$ için $\chi_k(x \mapsto ax + b) = i^{k\ell}$ olur. $20 = 4 \cdot 1 + 16$ olduğundan beşinci karakterin derecesi $4$'tür. $\theta$, $\zeta = e^{2\pi i/5}$ olmak üzere $T$'nin $\theta(x \mapsto x + b) = \zeta^b$ karakteri olsun. Sınıf formülü $\operatorname{Ind}_T^{F_{20}}\theta(1) = 4$ verir; ötelemelerde ise
$$ \operatorname{Ind}\theta(x \mapsto x + 1) = \tfrac{20}{5 \cdot 4}(\zeta + \zeta^2 + \zeta^3 + \zeta^4) = -1. $$
Öteki sınıfların $T$ ile kesişimi boştur, dolayısıyla $\operatorname{Ind}\theta = 4, -1, 0, 0, 0$ olur. Normu $\frac{1}{20}(16 + 4) = 1$'dir ve tablo tamamdır (@fig:indr-f20-table).

::: figure fig:indr-f20-table {fig=a8-indr-f20-table width=0.95}
$F_{20}$'nin, $1$, $x + 1$, $4x$, $2x$ ve $3x$ sınıfları üzerindeki karakter tablosu; sınıf büyüklükleri üsttedir. Dört doğrusal karakter $C_4$ bölüm grubundan gelir ve $T$ üzerinde sabittir. Son satır $T$'den indüklenmiştir ve $T$'nin dışında, renklendirilmiş hücrelerde, $0$'dır.
:::

$F_{20}$ grubu $\mathbb{Z}/5$ üzerinde iki kat geçişlidir de. Ötelemeler sayesinde geçişlidir ve $0$'ın $\{x \mapsto ax\}$ sabitleyeni öteki dört nokta üzerinde geçişlidir. Bir öteleme hiçbir noktayı sabit bırakmaz, öteki her eleman ise tam olarak bir noktayı sabit bırakır. Demek ki $\pi = 5, 0, 1, 1, 1$ olur ve $\pi - 1 = 4, -1, 0, 0, 0$ yine indüklenmiş karakterdir. @exr:indr-affine-p aynısını, $p$ asal olmak üzere $\mathbb{Z}/p$ için yapar.

::: check chk:indr-tables
1. $C_3 = \langle (1\ 2\ 3) \rangle$ olmak üzere $\operatorname{Ind}_{C_3}^{A_4}1$'i hesaplayın ve ayrıştırın.
2. $Q_8$'in indirgenemez karakterlerinin derecelerini @prop:indr-abelian-subgroup ile sınırlayın.
3. $\operatorname{Ind}_T^{F_{20}}\theta^2 = \operatorname{Ind}_T^{F_{20}}\theta$ olduğunu gösterin.
:::
