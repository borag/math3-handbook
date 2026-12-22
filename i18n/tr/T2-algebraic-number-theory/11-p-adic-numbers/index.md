---
title: "p-adik sayılara ilk bakış"
source: content/T2-algebraic-number-theory/11-p-adic-numbers/index.md
source_hash: "44274b41"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x^2 = 2$ denkleminin bir çözümü var mıdır? $\mathbb{Q}$'da hiç yoktur, $\mathbb{R}$'de ise iki tane vardır. Şimdi soruyu $7$ modülünde, $49$ modülünde, $343$ modülünde ve böyle devam ederek sorun. Cevap her zaman evettir. $3$, $10$, $108$, $2166$ sayıları onu $7$, $7^2$, $7^3$, $7^4$ modüllerinde çözer ve her biri kendinden öncekini devam ettirir. @fig:padl-opening çözümleri, iç içe duran sınıflar olarak gösterir.

::: figure fig:padl-opening {fig=t2-padl-opening width=0.95}
$x^2 \equiv 2$'nin $7$, $49$, $343$ ve $2401$ modüllerindeki, $3$ ile başlayan çözümleri. Birinci çubuk $7$ modülündeki sınıfları gösterir. Alttaki her çubuk, dolu sınıfın yedi alt sınıfını gösterir ve bunlardan tam olarak biri bir sonraki denkliğin çözümlerini içerir.
:::

Sınıflar tek bir noktaya büzülür ve bu nokta, $\xi^2 = 2$ olan bir $\xi$ sayısıdır. Ne rasyonel ne de gerçektir. $7$-adik sayıların $\mathbb{Q}_7$ cisminde yaşar. Her $p$ asalı için böyle bir $\mathbb{Q}_p$ cismi vardır. Gerçek sayılar cismi ve $\mathbb{Q}_p$ cisimleri $\mathbb{Q}$'nun bütün tamlamalarıdır. Onlarda denklemler kolaylaşır ve çoğu zaman hepsi için verilen cevaplar birlikte $\mathbb{Q}$'daki cevabı verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{Q}$ üzerindeki bütün mutlak değerleri listelemek ve listenin tam olduğunu ispatlamak;
- $p$-adik sayılarla, basamaklarını kullanarak hesap yapmak;
- iyi bir yaklaşık değerden bir polinomun $\mathbb{Z}_p$'deki bir kökünü bulmak ve Newton yönteminin ne kadar hızlı yakınsadığını söylemek;
- bir $p$-adik kuvvet serisinin sıfırlarının sayısını sınırlamak ve bu sınırla $x^2 + 7 = 2^n$ denklemini çözmek;
- $\mathbb{R}$'ye ve sonlu sayıda $\mathbb{Q}_p$ cismine bakarak bir $ax^2 + by^2 + cz^2 = 0$ koniğinin rasyonel bir noktası olup olmadığına karar vermek;
- bir sayı cismi üzerindeki bütün mutlak değerleri listelemek ve $p$'nin üstündeki asalları ve $ef$ çarpımlarını $\mathbb{Q}_p$ üzerinde bir çarpanlara ayırmadan okumak.

## Ön koşullar

N3'ten [[p-adic-absolute-value|$p$-adik mutlak değer]] (Bölüm 1), bir metrik uzayın, $\mathbb{Q}_p$ üzerine ilk olgularla birlikte [[completion|tamlaması]] (Bölüm 3) ve [[compact-set|kompaktlık]] (Bölüm 4) gerekir. A7'den Bölüm 10'un [[discrete-valuation-ring|ayrık değerleme halkaları]] gerekir. Bu ciltten Bölüm 1-4'teki asallar ve normlar gerekir. Bölüm 8'in iki sonucu da gerekir: $\mathbb{Q}(\sqrt{-7})$'nin birimleri ve Legendre teoremi.

Bu bölümde $p$ bir asal sayıdır, $v_p$, $p$-adik değerlemedir ve $x \neq 0$ için $\lvert x \rvert_p = p^{-v_p(x)}$'tir. $\mathbb{Q}$ üzerindeki alışılmış mutlak değer, ötekilerin yanında durduğunda $\lvert x \rvert_\infty$ ile yazılır.
