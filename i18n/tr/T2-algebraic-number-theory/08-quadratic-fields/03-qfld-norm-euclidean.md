---
title: "Kalanlı bölmesi olan sanal cisimler"
source: content/T2-algebraic-number-theory/08-quadratic-fields/03-qfld-norm-euclidean.md
source_hash: "dd028431"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}[i]$'de kalanlı bölme yapılır ve bundan tek türlü çarpanlama çıkar. Aynı yöntem hangi kuadratik cisimler için işler? Bir sanal cisimde tam sayılar düzlemde bir kafestir ve soru diskler üzerine bir soruya dönüşür.

## Birimler

$d < 0$ için birimler azdır. Bir birimin normu $1$'dir, dolayısıyla birim çember üzerindedir. Birim çember üzerindeki tam sayılar, $x^2 + \lvert d \rvert y^2 = 4$ olan $(x + y\sqrt d)/2$ sayılarıdır. Bu denklemin $d = -3$ için $6$, $d = -4$ için $4$ çözümü vardır. Öteki her $d < 0$ için $\lvert d \rvert > 4$'tür, dolayısıyla $y = 0$'dır ve birimler $1$ ve $-1$'dir. Bu birimlerin hepsi @ex:nfld-quadratic-units örneğinin birim kökleridir. Gerçek cisimlerin sonsuz sayıda birimi vardır (@sec:qfld-real).

## Norma göre bölme

::: definition def:qfld-norm-euclidean (Norma göre Öklid cismi)
$K$ bir kuadratik cisim olsun. $\beta \neq 0$ olan her $\alpha, \beta \in \mathcal{O}_K$ için $\alpha = \kappa\beta + \rho$ ve $\lvert \operatorname{N}(\rho) \rvert < \lvert \operatorname{N}(\beta) \rvert$ olan $\kappa, \rho \in \mathcal{O}_K$ varsa $K$'ye **norma göre Öklid cismi** (norm-Euclidean field) denir.
:::

::: lean def:qfld-norm-euclidean
:::

$\beta$'ya bölün. Koşul, her $\xi \in K$ için $\lvert \operatorname{N}(\xi - \kappa) \rvert < 1$ olan bir $\kappa$ tam sayısı olduğunu söyler. Norma göre bir Öklid cisminde her ideal esastır, çünkü idealin, $\lvert \operatorname{N} \rvert$ değeri en küçük olan sıfırdan farklı bir elemanı öteki elemanları böler.

$d < 0$ olsun. O zaman $\operatorname{N}(\xi - \kappa) = \lvert \xi - \kappa \rvert^2$, düzlemdeki bir uzaklığın karesidir. Demek ki $K$ ancak ve ancak tam sayıların çevresindeki açık birim diskler $K$'nin bütün noktalarını örtüyorsa norma göre Öklid cismidir. @fig:qfld-euclidean, bunların örttüğü bir cismi ve örtmediği bir cismi gösterir.

::: figure fig:qfld-euclidean {fig=t2-qfld-euclidean width=0.95}
Solda $\mathbb{Q}(\sqrt{-11})$'in, sağda $\mathbb{Q}(\sqrt{-15})$'in tam sayıları, çevrelerindeki birim disklerle. Solda diskler düzlemi örter. Sağda küçük boşluklar kalır ve cismin işaretli noktası bunlardan birindedir.
:::

::: theorem thm:qfld-norm-euclidean (Norma göre Öklid olan sanal cisimler) {lean="none: the five norm-Euclidean imaginary quadratic fields need a covering argument for each of them and a counterexample for every other field, which Mathlib does not have"}
Bir sanal kuadratik cisim ancak ve ancak diskriminantı $-3$, $-4$, $-7$, $-8$ ya da $-11$ ise norma göre Öklid cismidir.
:::

::: proof
Tam sayılar yatay sıralar üzerindedir. Her sırada aralarındaki uzaklık $1$'dir. $d = 4m$ için sıraların uzaklığı $\sqrt{\lvert m \rvert}$'dir ve sıralar tam olarak birbirinin üstünde durur. Tek sayı olan $d$ için sıraların uzaklığı $\sqrt{\lvert d \rvert}/2$'dir ve her sıra bir sonrakine göre $1/2$ kaymıştır.

*Listedeki cisimler.* $\xi \in K$ olsun. En yakın sıranın $\xi$'ye uzaklığı, iki sıranın uzaklığının en çok yarısıdır ve bu sırada, yatay uzaklığı en çok $1/2$ olan bir $\kappa$ tam sayısı vardır. Demek ki $\lvert \xi - \kappa \rvert^2 \leq \frac14 + \frac{\lvert d \rvert}{16}$ olur. Bu, tek sayı olan $d$ için ve $d = 4m$ için geçerlidir. $\lvert d \rvert < 12$ için $1$'den küçüktür ve bu, $-3, -4, -7, -8, -11$'i kapsar.

*Listede olmayan, çift sayı olan diskriminantlar.* $d = 4m$ olsun. $m \equiv 2, 3 \pmod 4$ ve $m \neq -1, -2$ olduğundan $m \leq -5$'tir. Bir dikdörtgenin $\xi = (1 + \sqrt m)/2$ merkezinin bütün sütunlara ve sıralara uzaklıkları $\geq \frac12$ ve $\geq \frac12\sqrt{\lvert m \rvert}$'dir. Demek ki bütün $\kappa$ tam sayıları için $\operatorname{N}(\xi - \kappa) \geq (1 + \lvert m \rvert)/4 \geq 3/2$ olur.

*Listede olmayan, tek sayı olan diskriminantlar.* $D = \lvert d \rvert$ olsun. $-12$ ile $0$ arasındaki temel diskriminantlardan tek sayı olanlar $-3, -7, -11$'dir, dolayısıyla $D \geq 15$'tir. Şu noktayı alın:
$$ \xi = \frac12 + \frac{D - 1}{4D}\sqrt d , \qquad \operatorname{Im}\xi = \frac{D - 1}{4\sqrt D} . $$ {#eq:qfld-center}
Bunun $0$'a, $1$'e ve $(1 + \sqrt d)/2$'ye uzaklığı aynı $R$ sayısıdır, çünkü şu geçerlidir:
$$ R^2 = \frac14 + \frac{(D - 1)^2}{16D} = \frac{(D + 1)^2}{16D} = \Bigl(\frac{\sqrt D}{2} - \frac{D - 1}{4\sqrt D}\Bigr)^2 . $$
$0$'ın sırasındaki bütün tam sayıların $\xi$'ye yatay uzaklığı en az $\frac12$'dir, dolayısıyla uzaklıkları en az $R$'dir. Öteki bütün sıraların $\xi$'ye düşey uzaklığı en az $\frac{\sqrt D}{2} - \operatorname{Im}\xi = R$'dir ya da aşağıda daha büyüktür. Demek ki her tam sayının $\xi$'ye uzaklığı en az $R$'dir. Şimdi $R \geq 1$, $D + 1 \geq 4\sqrt D$ ya da $\sqrt D \geq 2 + \sqrt 3$ demektir ve bu $D \geq 14$ için geçerlidir. Demek ki her $\kappa$ için $\operatorname{N}(\xi - \kappa) \geq 1$ olur.
:::

$d = -15$ için $R^2 = 256/240 = 16/15$ elde ederiz. Diskler $\frac12 + \frac{7}{30}\sqrt{-15}$ noktasını küçük bir uzaklıkla kaçırır (@fig:qfld-euclidean).

## Bölme olmadan esas idealler

Teorem yalnızca norm hakkında konuşur. Kalanları başka bir fonksiyon ölçebilir mi? $d = -19$ için cevap hayırdır. @ex:qfld-class-numbers örneğinde bu cismin yalnızca esas idealleri olduğunu göreceğiz. Ama @exr:ufd-motzkin alıştırması, Motzkin'i [@motzkin1949] izleyerek, onun halkasının hiçbir türden Öklid fonksiyonu olmadığını gösterir.

Gerçek cisimlerde $\xi$ ve $\kappa$ birbirinden uzakken $\xi - \kappa$'nın normu küçük olabilir, dolayısıyla daha çok cisimde bölme vardır. Tam olarak $16$ tane norma göre Öklid olan gerçek kuadratik cisim vardır ve listeyi @exr:qfld-real-euclidean alıştırmasında ifade ediyoruz. $\mathbb{Q}(\sqrt{14})$ cismi bunlardan biri değildir, ama Harper $\mathbb{Z}[\sqrt{14}]$'ün başka bir Öklid fonksiyonu olduğunu ispatladı [@harper2004].

::: check chk:qfld-norm-euclidean
1. $\mathbb{Q}(\sqrt{-7})$'de $5$'i $1 + \sqrt{-7}$'ye, normu $8$'den küçük olan bir kalanla bölün.
2. $\mathbb{Q}(\sqrt{-5})$'in, bütün tam sayılara norm uzaklığı en az $1$ olan bir noktasını bulun. @thm:qfld-norm-euclidean teoremi $d = -20$ için ne söyler?
3. $\mathcal{O}_K$'den küçük olan $\mathbb{Z}[\sqrt{-3}]$ için, $K$'nin, en yakın elemanlara norm uzaklığı tam olarak $1$ olan bir noktasını bulun. Teorem neden bununla çelişmez?
:::
