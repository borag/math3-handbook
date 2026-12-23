---
title: "Uzunluk"
source: content/A9-lie-algebras/08-weyl-group/04-wgrp-length.md
source_hash: "680b0b6d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$W$'nin bir elemanı, birçok biçimde, basit yansımaların bir çarpımıdır. Böyle bir çarpım ne kadar kısa olabilir ve bunu arama yapmadan nasıl görürüz?

## Kelimeler

Bir kelime, $1$'den $\ell$'ye kadar indislerin sonlu bir $(i_1, \dots, i_k)$ dizisidir. Çarpımı $s_{i_1}s_{i_2}\cdots s_{i_k}$'dir ve bir vektör üzerinde önce son harfi olan $s_{i_k}$ etki eder. @thm:wgrp-generated gereğince her $w \in W$ bir kelimenin çarpımıdır.

::: definition def:wgrp-length (Uzunluk)
$w \in W$, $k$ basit yansımanın bir çarpımı olacak biçimdeki en küçük $k$'ye $w$'nin **Weyl grubunda uzunluk**u (length in the Weyl group) denir. $\ell(w)$ yazarız. $w$'nin en kısa kelimesi, $\ell(w)$ harfli ve çarpımı $w$ olan bir kelimedir.
:::

::: lean def:wgrp-length
:::

Uzunluk tabana bağlıdır. Yalnızca $w = e$ için $\ell(w) = 0$'dır ve $\ell(w) = 1$ ancak ve ancak $w$ bir basit yansıma ise geçerlidir. Ters sıradaki kelime $w^{-1}$'i verir, dolayısıyla $\ell(w^{-1}) = \ell(w)$'dir.

Her yansımanın determinantı $-1$'dir. Demek ki $w$'nin $k$ harfli her kelimesi için $\det w = (-1)^k$'dir ve $w$'nin bütün kelimelerinin uzunluklarının paritesi aynıdır. Tek bir basit yansımayla çarpmak $\ell$'yi en çok $1$ değiştirir ve pariteyi değiştirir. Demek ki $\ell(ws_i)$, $\ell(w) + 1$ ya da $\ell(w) - 1$'dir.

Uzunluk, bir [[cayley-graph|Cayley çizgesi]]nde (@def:cos-cayley-graph) bir uzaklıktır. $W$'nin her elemanı için bir köşe ve her $i$ için $w$ ile $ws_i$ arasında bir çizgi çizin. O zaman $\ell(w)$, $e$'den $w$'ye giden çizgilerin en küçük sayısıdır (@fig:wgrp-cayley-a2).

::: figure fig:wgrp-cayley-a2 {fig=a9-wgrp-cayley-a2 width=0.5}
$W(A_2)$'nin Cayley çizgesi bir altıgendir. Kalın düz bir çizgi $w$ ile $ws_1$'i, ince kesikli bir çizgi $w$ ile $ws_2$'yi birleştirir. $e$'den uzaklığı $0$, $1$, $2$, $3$ olan elemanların sayıları $1$, $2$, $2$, $1$'dir.
:::

## Negatif olan kökler

$w \in W$ için şöyle olsun:
$$ \operatorname{Inv}(w) = \{\beta \in \Phi^+ : w\beta \in \Phi^-\} , \qquad n(w) = \lvert\operatorname{Inv}(w)\rvert . $$ {#eq:wgrp-inversions}
Örneğin @lem:wgrp-simple-permutes gereğince $\operatorname{Inv}(s_i) = \{\alpha_i\}$'dir. @fig:wgrp-inversions iki elemanlı bir küme gösterir.

::: figure fig:wgrp-inversions {fig=a9-wgrp-inversions width=1}
(a) $A_2$'nin pozitif kökleri. (b) $w = s_1s_2$ ile görüntüleri. Kalın çizilen iki kök, $\alpha_2$ ve $\alpha_1 + \alpha_2$, sırasıyla $-\alpha_1 - \alpha_2$ ve $-\alpha_1$'e gider, dolayısıyla $\operatorname{Inv}(w)$'yi oluşturur. Üçüncü kök olan $\alpha_1$, $\alpha_2$'ye gider. Kesikli çizgi pozitif kökleri negatif köklerden ayırır.
:::

$w$'yi sağdan $s_i$ ile çarptığımızda ne olur? $s_i$ dönüşümü $\beta \neq \alpha_i$ pozitif köklerini permüte eder. Böyle bir kök için $ws_i(\beta) = w(s_i\beta)$'dır, dolayısıyla $\beta$ ancak ve ancak $s_i\beta \in \operatorname{Inv}(w)$ ise $\beta \in \operatorname{Inv}(ws_i)$ koşulunu sağlar. Ayrıca $ws_i(\alpha_i) = -w\alpha_i$'dir, dolayısıyla $\alpha_i$ iki kümeden tam olarak birindedir. Bu şunu verir:
$$ n(ws_i) = \begin{cases} n(w) + 1 & \text{eğer } w\alpha_i \in \Phi^+ , \\ n(w) - 1 & \text{eğer } w\alpha_i \in \Phi^- . \end{cases} $$ {#eq:wgrp-step}
Birinci durumda $\operatorname{Inv}(ws_i) = s_i\operatorname{Inv}(w) \cup \{\alpha_i\}$'dir. $n(e) = 0$ olduğundan $k$ basit yansımanın bir çarpımı için $n(w) \leq k$'dir. Demek ki $n(w) \leq \ell(w)$'dir.

## Harfleri silme

::: lemma lem:wgrp-deletion (Silme koşulu) {lean="none: Mathlib has Coxeter systems, but does not make the Weyl group of a root system one"}
$w = s_{i_1}s_{i_2}\cdots s_{i_k}$ olsun.

1. Bir $\alpha_j$ basit kökü için $w\alpha_j \in \Phi^-$ ise $ws_j$, $(i_1, \dots, i_k)$ kelimesinin tek bir harfi atılmış hâlinin çarpımıdır.
2. $n(w) < k$ ise $w$, $(i_1, \dots, i_k)$ kelimesinin iki harfi atılmış hâlinin çarpımıdır. Özellikle bu, kelime $w$'nin en kısa bir kelimesi değilse geçerlidir.
:::

::: proof
1. $\alpha_j$ kökünü kelime boyunca sağdan sola izleyin: $\beta_k = \alpha_j$ ve $a = k, \dots, 1$ için $\beta_{a-1} = s_{i_a}\beta_a$ koyun. O zaman $\beta_k$ pozitif, $\beta_0 = w\alpha_j$ negatiftir. Demek ki $\beta_a$ pozitif ve $\beta_{a-1} = s_{i_a}\beta_a$ negatif olacak biçimde bir $a$ vardır. @lem:wgrp-simple-permutes gereğince bu yalnızca $\beta_a = \alpha_{i_a}$ için olur. $u = s_{i_{a+1}}\cdots s_{i_k}$ olsun. O zaman $u\alpha_j = \beta_a = \alpha_{i_a}$'dır ve @prop:wgrp-finite önermesinin 3. maddesi $us_ju^{-1} = s_{i_a}$, dolayısıyla $s_{i_a}u = us_j$ verir. Demek ki
$$ ws_j = s_{i_1}\cdots s_{i_{a-1}}\, s_{i_a}u\, s_j = s_{i_1}\cdots s_{i_{a-1}}\, us_js_j = s_{i_1}\cdots s_{i_{a-1}}\, s_{i_{a+1}}\cdots s_{i_k} , $$ {#eq:wgrp-exchange}
bu da kelimenin $i_a$ harfi olmayan hâlidir.

2. $0 \leq b \leq k$ için $w_b = s_{i_1}\cdots s_{i_b}$ olsun. @eq:wgrp-step gereğince $n(w_b)$ sayısı her adımda $1$ değişir. $0$'da başlar ve $n(w) < k$'de biter, dolayısıyla her adımda artmaz. Demek ki $w_{b-1}\alpha_{i_b} \in \Phi^-$ olan bir $b$ vardır. 1. maddeye göre $w_b = w_{b-1}s_{i_b}$, $(i_1, \dots, i_{b-1})$'in tek bir harfi atılmış hâlinin çarpımıdır. $i_{b+1}, \dots, i_k$'yi sona ekleyin: çarpım $w$'dir ve iki harf eksiktir. Kelime en kısa bir kelime değilse $n(w) \leq \ell(w) < k$'dir.
:::

1\. maddeye değişim özelliği denir. Onu $w = s_{i_1}\cdots s_{i_{a-1}}s_{i_{a+1}}\cdots s_{i_k}s_j$ diye yazabiliriz. Sondaki yeni $j$ harfi, kelimedeki $i_a$ harfinin yerini alır.

::: example ex:wgrp-shorten (Bir kelimeyi kısaltma)
$A_2$'de $s_2s_1s_2s_1$ kelimesini alın. $n$'yi @eq:wgrp-step ile izleyin. $s_2(\alpha_1) = \alpha_1 + \alpha_2$ ve $s_2s_1(\alpha_2) = s_2(\alpha_1 + \alpha_2) = \alpha_1$'dir, dolayısıyla $n$, üç harfin ardından sırayla $1$, $2$, $3$'tür. Sonra $s_2s_1s_2(\alpha_1) = s_2s_1(\alpha_1 + \alpha_2) = s_2(\alpha_2) = -\alpha_2$ negatiftir, dolayısıyla $b = 4$'tür. $\alpha_1$'i sağdan izleriz: $\alpha_1 \mapsto \alpha_1 + \alpha_2 \mapsto \alpha_2 \mapsto -\alpha_2$. İşaret, kelimenin birinci harfinde değişir, dolayısıyla $a = 1$'dir. Birinci ve dördüncü harfi atar ve $s_2s_1s_2s_1 = s_1s_2$ elde ederiz.
:::

## Uzunluk formülü

::: proposition prop:wgrp-length-inversions (Uzunluk ve inversiyonlar) {lean="none: needs the Weyl group as a Coxeter system with its length, which Mathlib does not give for root systems"}
$w \in W$ olsun.

1. $\ell(w) = n(w)$'dir: uzunluk, $w$'nin negatif köklere gönderdiği pozitif köklerin sayısıdır.
2. $w\alpha_i$ pozitif ise $\ell(ws_i) = \ell(w) + 1$, $w\alpha_i$ negatif ise $\ell(ws_i) = \ell(w) - 1$'dir.
3. $(i_1, \dots, i_k)$, $w$'nin en kısa bir kelimesi ise $\operatorname{Inv}(w)$, $1 \leq a \leq k$ olan $k$ tane $s_{i_k}s_{i_{k-1}}\cdots s_{i_{a+1}}(\alpha_{i_a})$ kökünden oluşur.
:::

::: proof
1. $n(w) \leq \ell(w)$ olduğunu biliyoruz. $n(w) < \ell(w)$ ise @lem:wgrp-deletion, $w$'nin en kısa bir kelimesinden iki harf atar ve çarpımı $w$ olarak bırakır. Bu bir çelişkidir.

2. Bu, @eq:wgrp-step ile 1. maddedir.

3. $w_b = s_{i_1}\cdots s_{i_b}$ olsun. $n(w) = k$ olduğundan $n(w_b)$ sayısı $k$ adımın her birinde artar. Demek ki $1 \leq b \leq k$ için $\operatorname{Inv}(w_b) = s_{i_b}\operatorname{Inv}(w_{b-1}) \cup \{\alpha_{i_b}\}$'dir. $b$ üzerinden tümevarım $w_b$ için listeyi verir ve $b = k$ iddiadır.
:::

Demek ki bütün $w$'ler için $\ell(w) \leq N$'dir. Bir uzunluğu bulmak için aramaya gerek yoktur.

::: algorithm alg:wgrp-length (Bir elemanın uzunluğu)
Girdi: çarpımı $w$ olan bir kelime ve $\Delta$'daki katsayılarıyla pozitif kökler. Çıktı: $\ell(w)$.

1. Her $\beta$ pozitif kökü için kelimenin harflerini, son harften başlayarak, $\beta$'ya uygulayın.
2. Görüntüsünün negatif bir katsayısı olan $\beta$'ların sayısını döndürün.
:::

```go file=examples/A9/weyl/weyl.go region=length
for _, b := range pos {
    if Negative(Apply(a, word, b)) {
        n++
    }
}
```

$A_n$'de formül permütasyonlar hakkındadır. Pozitif kökler $i < j$ olan $\varepsilon_i - \varepsilon_j$'lerdir ve $w(\varepsilon_i - \varepsilon_j) = \varepsilon_{w(i)} - \varepsilon_{w(j)}$'dir. Demek ki $\ell(w)$, $w(i) > w(j)$ olan $i < j$ çiftlerinin, yani permütasyonun inversiyonlarının sayısıdır. $3142$ permütasyonu için yanlış sıradaki değer çiftleri $31$, $32$ ve $42$'dir, dolayısıyla uzunluk $3$'tür.

@fig:wgrp-length-a3, $W(A_3)$ içindeki her uzunluktaki elemanların $1, 3, 5, 6, 5, 3, 1$ sayılarını gösterir. Bunları başka bir tipte saymak için @alg:wgrp-orbit algoritmasını her $j$ için $p_j = 1$ olan noktadan çalıştırın. Bir sonraki kısım, bu yörüngenin $W$'nin her elemanı için tam olarak bir noktası olduğunu gösterir. $wv$ noktasına giden adımların sayısı $\ell(w)$'dir.

::: figure fig:wgrp-length-a3 {fig=a9-wgrp-length-a3 width=1}
$W(A_3) = S_4$'ün $24$ elemanı, uzunluğa göre satırlar hâlinde; her biri $w(1)w(2)w(3)w(4)$ listesi olarak yazılmıştır. Uzunluk solda, bu uzunluktaki elemanların sayısı sağdadır. $36$ çizgi, $w$ ile $ws_i$'yi birleştirir; $ws_i$'de listenin komşu iki yeri birbiriyle değiştirilir.
:::

::: check chk:wgrp-length
1. $s_1s_2s_1s_2s_1$'in $W(B_2)$'deki ve $W(A_2)$'deki uzunluğunu bulun.
2. $w = 4231$ permütasyonu $S_4$'te bir transpozisyondur. Uzunluğu nedir?
3. $\ell(w) = 5$ ve $w\alpha_1 \in \Phi^-$ olsun. $\ell(ws_1)$ ve $\ell(w^{-1})$ nedir? $w$'nin $s_1$ ile biten en kısa bir kelimesi var mıdır?
:::
