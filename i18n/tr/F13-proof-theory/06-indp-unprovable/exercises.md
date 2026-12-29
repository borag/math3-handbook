---
title: Alıştırmalar
source: content/F13-proof-theory/06-indp-unprovable/exercises.md
source_hash: "e73c74cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:indp-from-five {level=1}
5'ten başlayan Goodstein dizisini dört adım hesaplayın. Her terimi kalıtsal yazımla yazın ve ordinalini verin.
:::

::: exercise exr:indp-small-ordinals {level=1}
$m = 5, 6, 7, 8, 9, 10$ için $o_2(m)$'yi bulun. Bu ordinallerden hangileri limittir?
:::

::: exercise exr:indp-two-heads {level=1}
Bir hidranın kökünün bir çocuğu, bu çocuğun iki başı vardır. Herkül her zaman sağdaki başı keser ve 1 numaralı aşamada başlar. Kökte olmayan bir başa gelen her kesimden önceki aşamayı ve ordinali yazın. Savaş kaç adım sürer?
:::

::: exercise exr:indp-large-subsets {level=1}
$\{1, 2, 3, 4, 5\}$'in kaç alt kümesi görece büyüktür? Bunları en küçük elemanlarına göre sıralayın.
:::

::: exercise exr:indp-last-phase {level=2}
$m \ge 2$ olsun ve $L$, $m$'den başlayan Goodstein dizisinin son tabanı olsun.

1. Şunu gösterin: $b$ tabanındaki terim en az $b$ ise sonraki terim en az onun kadar büyüktür. Terim $b$'den küçükse ve 0 değilse sonraki terim 1 eksiktir.
2. $b$, terimin en az $b$ olduğu son taban olsun. Terimin $b$'ye eşit olduğunu gösterin.
3. $L = 2b + 1$ olduğu ve $b$'nin dizinin en büyük terimi olduğu sonucuna varın. Demek ki son taban her $m \ge 2$ için tek sayıdır. 4'ten başlayan dizinin en büyük terimi nedir?
:::

::: exercise exr:indp-other-bases {level=2}
$2 = b_0 \le b_1 \le b_2 \le \dots$, azalmayan herhangi bir taban dizisi olsun. $b_0$ tabanında bir $m$ sayısıyla başlayın. $i$ numaralı adımda sayıyı kalıtsal $b_i$ tabanında yazın, her $b_i$'nin yerine $b_{i + 1}$ koyun ve 1 çıkarın.

1. Bu dizinin de 0'a ulaştığını gösterin.
2. Bütün $i$ için $b_i = 2$ ise 3'ten başlayınca kaç adım sürer? $b_i = 2^{i + 1}$ ise kaç adım sürer?
3. Tabanları bir rakip seçiyor. 3'ten başlayınca adım sayısının, rakibin bütün seçimleri için geçerli bir sınırı var mıdır?
:::

::: exercise exr:indp-hardy-omega-one {level=2}

1. $H_{\omega + 1}(2)$'yi hesaplayan yürüyüşün bütün durumlarını (kod ve sayı) yazın. 3'ten başlayan Goodstein dizisinin terimlerine ait durumları işaretleyin. Hangi durum geriye kalır ve neden?
2. $a, c < b$ ve $m = a b + c$ olsun. $b$ tabanında $m$'den başlayan dizinin son tabanının $2^a (b + c + 1) - 1$ olduğunu gösterin.
3. 10 tabanında 99'dan başlayan dizinin adım sayısını bulun.
:::

::: exercise exr:indp-star-hydra {level=2}
Bir yıldız hidranın kökünde $c \ge 1$ boyun ve her boyunda bir baş vardır. Demek ki ordinali $\omega \cdot c$'dir. Savaş 1 numaralı aşamada başlar.

1. Herkül boyunlardaki başları $n_1 < n_2 < \dots < n_c$ numaralı aşamalarda keser. Öbür aşamalarda ne yaparsa yapsın savaşın $2c + n_1 + n_2 + \dots + n_c$ adım sürdüğünü gösterin.
2. En kısa savaşı ve en uzun savaşı bulun. En uzununun $3 \cdot 2^c - 3$ adımı olduğunu gösterin.
:::

::: exercise exr:indp-stupid {level=2}
Herkül $\omega^2$ hidrasıyla 1 numaralı aşamadan başlayarak savaşır ve olabildiğince geç kazanmak ister.

1. Bir savaşın alabileceği bütün uzunlukları ve en uzunu için bir strateji bulun.
2. Şimdi savaş $s \ge 1$ numaralı aşamada başlasın. En kısa ve en uzun savaş için formüller bulun. İkisinden hangisi $s$'nin bir polinomu gibi büyür?
:::

::: exercise exr:indp-embedding {level=2}
Köklü sonlu ağaçlar için @sec:indp-outlook kısmının gömmelerini ve @eq:indp-hydra-ordinal ordinallerini kullanıyoruz.

1. $S$, $T$'ye gömülebilir olsun. $S$'nin ordinalinin en çok $T$'nin ordinali olduğunu gösterin.
2. $S$'nin ordinali $T$'ninkinden küçük olan ve $S$'nin $T$'ye gömülemediği iki $S$ ve $T$ ağacı verin.
3. Bir savaşın hiçbir hidrasının aynı savaşın sonraki bir hidrasına gömülemediği sonucuna varın.
:::

::: exercise exr:indp-finite-ramsey {level=2}

1. Sonlu Ramsey teoremini @thm:indp-ramsey teoreminden ispatlayın. Teorem şunu söyler: bütün $k, c \ge 1$ ve bütün $m$ için öyle bir $N$ vardır ki $\{1, \dots, N\}$'nin $k$ elemanlı alt kümelerinin $c$ renkle her boyamasının $m$ elemanlı homojen bir kümesi olur.
2. Onu Paris-Harrington ilkesinden bir satırda ispatlayın.
:::

::: exercise exr:indp-pigeonhole-formulas {level=2}
$A(x)$ ve $F(x, i)$ aritmetiğin formülleri olsun. $\forall y \, \exists x > y \; B(x)$ yerine $\mathrm{Unb}_x \, B(x)$ yazarız. $\mathsf{PA}$'nın şunu ispatladığını gösterin:
$$ \forall c \, \Bigl( \mathrm{Unb}_x \, A(x) \wedge \forall x \, \bigl( A(x) \rightarrow \exists i < c \; F(x, i) \bigr) \rightarrow \exists i < c \; \mathrm{Unb}_x \, \bigl( A(x) \wedge F(x, i) \bigr) \Bigr) . $$
Bu, kümelerin yerinde formüllerle, $k = 1$ için @thm:indp-ramsey teoremidir. Tümevarımı hangi formül için kullanırsınız?
:::

::: exercise exr:indp-smallest-member {level=2}
Paris-Harrington ilkesinde $H$'nin büyüklüğü $H$'nin en küçük elemanıyla karşılaştırılır. $|H| \ge \min H$ yerine başka koşullar deniyoruz.

1. $|H| \ge \max H$ koşuluyla ilkenin yanlış olduğunu gösterin.
2. $f \colon \mathbb{N} \to \mathbb{N}$ herhangi bir fonksiyon olsun. $|H| \ge f(\min H)$ koşuluyla ilkenin doğru kaldığını gösterin.
3. $|H|$'nin en az $H$'nin en küçük ikinci elemanı kadar olması koşuluyla ilke doğru mudur?
4. Hangi koşul sonlu Ramsey teoremini verir?
:::

::: exercise exr:indp-good-colourings {level=2 compute=true}
$\{2, \dots, 7\}$ ikililerinin iki renkle bir boyamasının, en az üç elemanlı, görece büyük homojen bir kümesi yoksa bu boyamaya *kötü* deriz.

1. Bütün kötü boyamaları bulan bir program yazın. Kaç tane vardır?
2. Listeye bakın. Kötü boyamaların ortak yanı nedir?
3. 2\. maddedeki cevabınızı elle ispatlayın.
:::

::: exercise exr:indp-lean-values {level=2 lean=true}
Lean'de $B_b(m)$ artırmasını ve Goodstein dizisini tanımlayın. Lean'e 4'ten başlayan dizinin ilk sekiz terimini ve 3'ten başlayan dizinin tamamını kontrol ettirin. Sonra $m < b$ için $B_b(m) = m$ olduğunu ispatlayın.
:::

::: exercise exr:indp-square-by-hand {level=3}
4'ten başlayan diziyi bilgisayar ve Hardy hiyerarşisi olmadan izliyoruz. $\gamma$, aşağıdaki toplamların normal olduğu bir ordinal olsun.

1. $x$ tabanındaki bir terimin ordinali $\gamma + \omega$'dır. $\gamma$ ordinalinin $2x + 1$ tabanında geldiğini gösterin.
2. $x$ tabanındaki bir terimin ordinali, $e < x$ olmak üzere, $\gamma + \omega \cdot e$'dir. $\gamma$ hangi tabanda gelir?
3. $x$ tabanındaki bir terimin ordinali $\gamma + \omega^2$'dir. $\gamma$'nın $2^{x + 1} (x + 1) - 1$ tabanında geldiğini gösterin.
4. 3 tabanındaki $26$'dan $\omega^2 \cdot 2 + \omega$, $\omega^2 \cdot 2$, $\omega^2$ ve $0$ ordinallerine gidin ve dört tabanı bulun.
:::

::: exercise exr:indp-ph-pairs {level=3}
$\mathsf{PA}$'nın ikililer için Paris-Harrington ilkesini, bütün $c$, $m$ ve $n$ için ortak bir ispatla ispatladığını gösterin. $\mathsf{PA}$ içinde çalışın ve belirli $c$, $m$ ve $n$ için $[n, N] \to_* (m)^2_c$ olan bir $N$ olmadığını varsayın.

1. $n$'den başlayarak bütün sayı ikililerinin, $\{n, \dots, N\}$'ye her kısıtlaması kötü olan bir $F$ boyamasını bir formülle tanımlayın.
2. $k = 2$ için @thm:indp-ramsey teoreminin ispatı sonsuz $X_i$ kümeleri seçer. $X_i$'yi betimlemek için sonlu bir sayı listesinin yettiğini gösterin. $x_i$'lerin ve $c_i$'lerin dizisini bir formülle tanımlayın.
3. İspatı bitirin. Aynı yöntem bütün $k$ için ortak bir ispatla işleseydi, $\mathsf{PA}$ içinde ispatlanamayan hangi cümleyi elde ederdiniz?
:::

::: exercise exr:indp-ph-goodstein {level=4 source=ketonen1981}
$\mathsf{PA}$ içinde şunu gösteriyoruz: Paris-Harrington ilkesi her Goodstein dizisinin bittiğini gerektirir. Azalan ordinal dizilerini bu biçimde boyama fikri Ketonen ve Solovay'in çalışmasından gelir. $\mathsf{PA}$ içinde çalışın ve @sec:indp-goodstein kısmının $B$, $G$ ve $\hat{o}$ fonksiyon sembollerini kullanın.

1. $b \ge 2$ olsun. Şunu gösterin: $m \le m'$ ise bütün $j$ için $G(b, m, j) \le G(b, m', j)$ olur.
2. $E(n, d)$, $n$ tabanındaki kalıtsal yazımı $e_d$ olan sayı olsun. En az bir $n \ge 2$ ve $d \ge 1$ için, $n$ tabanında $E(n, d)$'den başlayan dizinin hiçbir zaman 0'a ulaşmadığını varsayalım. @lem:indp-colouring lemmasının ispatını bu dizinin $n + 1, \dots, M$ tabanlı sonlu bir parçası için okuyun. Hangi tümevarımları kullanır? Kodların iyi sıralı olduğunu nerede kullanır?
3. İlkeyi uygulayın ve bir çelişki elde edin. Demek ki, ilke aksiyom olarak eklenince $\mathsf{PA}$, $n$ tabanında $E(n, d)$'den başlayan bütün dizilerin bittiğini ispatlar.
4. @eq:indp-goodstein cümlesini sonuç olarak çıkarın. Bu, $\mathsf{PA}$'nın ilkeyi ispatlamadığının ikinci bir ispatını verir.
:::
