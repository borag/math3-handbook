---
title: "Eksik bir boyut"
source: content/G14-cohomology-of-schemes/01-sheaf-cohomology/01-shfc-opening.md
source_hash: "f48ce128"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Doğru üzerinde iki nokta

$k$ bir cisim ve $X = \mathbb{P}^1_k$, koordinatları $x$ ve $y$ olan projektif doğru olsun. $0$ noktası $(1 : 0)$, $\infty$ noktası $(0 : 1)$'dir. $xy$ formu bu iki noktada sıfır olur ve başka hiçbir yerde sıfır olmaz. $Z$, indirgenmiş yapısıyla $\{0, \infty\}$ kapalı alt şeması olsun. $i_\ast\mathcal{O}_Z$ demetinin $X$ üzerindeki bir kesiti, $k$'deki değerlerin bir $(a, b)$ ikilisidir. $X$ üzerindeki bu demet için $\mathcal{O}_Z$ yazarız.

$xy$ ile çarpma, $\mathcal{O}(-2)$'nin bir kesitini $Z$ üzerinde sıfır olan bir fonksiyona gönderir. Bu, $X$ üzerindeki demetlerin şu dizisini verir:
$$ 0 \to \mathcal{O}(-2) \xrightarrow{\ xy\ } \mathcal{O} \to \mathcal{O}_Z \to 0 . $$ {#eq:shfc-two-points}
Tam olduğunu kontrol ediyoruz. $x \neq 0$ açık kümesi üzerinde $\mathcal{O}(-2)$ demetinin tabanı $x^{-2}$'dir ve onun görüntüsü olan $xy \cdot x^{-2} = t$, $t = y/x$ koordinatıdır. Demek ki dizi, $k[t]$-modüllerinin $0 \to k[t] \xrightarrow{\ t\ } k[t] \to k \to 0$ dizisidir. Öteki açık küme, $x$ ile $y$ yer değiştirmek üzere aynıdır.

Şimdi $X$ üzerindeki kesitleri alın. @thm:qcoh-sections gereğince $\mathcal{O}(-2)$ demetinin $0$ dışında kesiti yoktur ve $\mathcal{O}$'nun yalnızca sabitleri vardır. Global kesitlerin dizisi şudur:
$$ 0 \to 0 \to k \to k^2 , \qquad c \mapsto (c, c) , $$ {#eq:shfc-two-sections}
ve son dönüşüm örten değildir. $k^2/k$ koçekirdeğinin boyutu $1$'dir. Bu, ilk sayfadaki eksik boyuttur.

## Eksik boyut nereye gider

$0$'daki değeri $1$, $\infty$'daki değeri $0$ olan bir fonksiyon kurmayı deneyin. $U_0 = \{x \neq 0\}$ üzerinde $f_0 = 1$, $U_1 = \{y \neq 0\}$ üzerinde $f_1 = 0$ alın. Her birinin, $Z$'nin kendi açık kümesinde bulunan noktasındaki değeri doğrudur. $U_0 \cap U_1$ üzerinde iki fonksiyonun farkı $f_1 - f_0 = -1$'dir. Bu fark $Z \cap U_0 \cap U_1 = \varnothing$ üzerinde sıfırdır, dolayısıyla $\mathcal{O}(-2)$'nin bir kesitinden gelir:
$$ -1 = xy \cdot s , \qquad s = -\frac{1}{xy} \in \Gamma(U_0 \cap U_1, \mathcal{O}(-2)) . $$ {#eq:shfc-obstacle}
İki fonksiyonu yine de düzeltebiliriz. $f_0$'ın bir düzeltmesi, $g_0$, $\mathcal{O}(-2)$'nin $U_0$ üzerindeki bir kesiti olmak üzere $xy\,g_0$'dır; $f_1$'in bir düzeltmesi, $g_1$, $U_1$ üzerinde olmak üzere $xy\,g_1$'dir. Düzeltilmiş fonksiyonlar, ancak ve ancak $s = g_0 - g_1$ ise uyuşur.

$\mathcal{O}(-2)$'nin $U_0 \cap U_1$ üzerindeki kesitlerinin tabanı, $a + b = -2$ olan $x^ay^b$'lerdir. $U_0$ üzerindekiler yalnızca $b \geq 0$ olanları, $U_1$ üzerindekiler yalnızca $a \geq 0$ olanları kullanır. $x^{-1}y^{-1}$ tek terimlisinde bu özelliklerin hiçbiri yoktur. Demek ki $s$ bir $g_0 - g_1$ farkı değildir ve aranan fonksiyon yoktur. Derecesi $-2$ olan öteki bütün tek terimlilerde $a \geq 0$ ya da $b \geq 0$'dır. Kesişim üzerindeki kesitler, düzeltmelere göre bölüm alındığında, şu uzayı oluşturur:
$$ \Gamma(U_0 \cap U_1, \mathcal{O}(-2)) \,/\, \bigl( \Gamma(U_0, \mathcal{O}(-2)) + \Gamma(U_1, \mathcal{O}(-2)) \bigr) = k \cdot x^{-1}y^{-1} $$ {#eq:shfc-two-cokernel}
bu uzayın boyutu $1$'dir. Eksik boyutu ikinci kez, bu sefer noktalar olmadan bulduk: uzay yalnızca $\mathcal{O}(-2)$ demetini kullanır.

A10'un dili de aynı şeyi söyler. @eq:shfc-two-points dizisinin [[long-exact-cohomology-sequence|uzun tam dizisi]] şudur:
$$ 0 \to 0 \to k \to k^2 \xrightarrow{\ \delta\ } H^1(X, \mathcal{O}(-2)) \to H^1(X, \mathcal{O}) \to \cdots . $$ {#eq:shfc-two-long}
Demek ki $k^2/k$, $H^1(X, \mathcal{O}(-2))$'nin bir alt uzayıdır. $(1, 0)$ ikilisinin $\delta$ altındaki görüntüsü, bu değerleri alan bir fonksiyonun önündeki engeldir.

## Üç nokta ve bir eğri

Üç nokta, derecesi $3$ olan bir form gerektirir. $Z = \{0, 1, \infty\}$ ve $1 = (1 : 1)$ olsun; bunlar $xy(x - y)$'nin sıfırlarıdır. Aynı adımlar şu diziyi verir:
$$ 0 \to \mathcal{O}(-3) \xrightarrow{\ xy(x - y)\ } \mathcal{O} \to \mathcal{O}_Z \to 0 , $$
global kesitler üzerinde ise $k \to k^3$'ü verir. İki boyut eksiktir. $U_0$ ile $U_1$'in kesişimi üzerinde, derecesi $-3$ olan ve iki üssü de negatif olan tek terimliler $x^{-1}y^{-2}$ ve $x^{-2}y^{-1}$'dir. Yine sayıları eksik boyutların sayısına eşittir.

Ortadaki $\mathcal{O}$ demetinin de bir $H^1(X, \mathcal{O})$ grubu vardır. Bölüm 2'nin gösterdiği gibi, doğru üzerinde bu grup sorun çıkarmaz. Başka eğriler üzerinde çıkarır. $C$, cebirsel kapalı bir $k$ cismi üzerinde pürüzsüz bir projektif eğri, $p$ ise $C$'nin bir noktası olsun. $\mathcal{O}(p)$, $p$'de en çok basit bir kutbu olan ve başka kutbu olmayan rasyonel fonksiyonların demeti olsun. $p$'deki bir $t$ yerel koordinatı şu tam diziyi verir:
$$ 0 \to \mathcal{O}_C \to \mathcal{O}(p) \to k_p \to 0 , \qquad f \mapsto (tf)(p) , $$ {#eq:shfc-one-pole}
burada $k_p$, $p$'deki $k$ [[skyscraper-sheaf|gökdelen demetidir]]. $p$'de basit bir kutbu olan ve başka kutbu olmayan bir fonksiyon var mıdır? $\mathbb{P}^1$ üzerinde böyle bir fonksiyon vardır: $t = 0$ noktasında $1/t$. Karakteristik $2$'den farklı iken $y^2 = x^3 - x$ kübik eğrisi üzerinde yoktur (@cor:cdiv-one-pole). Demek ki kübik eğri üzerinde $1 \in k$ elemanı kaldırılamaz ve $\delta(1)$, $H^1(C, \mathcal{O}_C)$'nin sıfırdan farklı bir elemanıdır. $\mathcal{O}_C$ demetinin grubu, $C$'nin projektif doğru olmadığını bilir.

Bu soruların her biri aynı biçimdedir. Bir $\mathcal{G}$ demeti bir $\mathcal{H}$ demetinin üzerine gönderilir ve $\mathcal{H}$'nin hangi kesitlerinin $\mathcal{G}$'nin kesitlerinden geldiğini sorarız. Buna $\mathcal{F}$ çekirdeği karar verir. Her $\mathcal{F}$ için engelleri $H^1(X, \mathcal{F})$ grubu alır ve bu grup $0$ ise bütün kesitler kaldırılır.

::: check chk:shfc-opening

1. $Z$, $X = \mathbb{P}^1_k$'nin $0$ noktası olsun. Tam dizinin solunda hangi demet durur? Kaç boyut eksiktir?
2. @eq:shfc-two-cokernel içindeki gibi, tek terimlilerle, $\mathcal{O}$ ve $\mathcal{O}(-1)$ demetleri için geriye hiçbir şey kalmadığını gösterin. $\mathcal{O}(-5)$ için hangi boyutu bulursunuz?
3. $Z$, $X$'in $y^2$ formuna ait kapalı alt şeması olsun. $\mathcal{O}_Z$'nin global kesitleri nedir ve bunların hangileri $X$ üzerindeki fonksiyonlardan gelir?
:::
