---
title: "Mars'tan resimler"
source: content/D5-coding-theory/09-reed-muller/01-rmc-opening.md
source_hash: "f5f528d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mariner 6 ve Mariner 7, 1969'da Mars'ın resimlerini gönderdi. Bir resim, her noktanın parlaklığı için bir tane olmak üzere, 6 bitlik sayıların bir listesiydi. Bir kodlayıcı her sayıyı 32 bitlik bir kelimeye dönüştürüyordu [@rice2024]. Mariner 9 aynı kodu 1971'de daha uzun bir kodun bir parçası olarak kullandı.

Kod doğrusaldır. Üreteç matrisinin altı satırı vardır: $11 \dots 1$ kelimesi ve @fig:rmc-opening içinde işaretli beş kelime. Bu beş kelimede $x$ konumundaki harf, $x = 0, 1, \dots, 31$ sayısının iki tabanındaki bir basamağıdır. Bu örüntüyü açıklamak için bir kelimeyi bir fonksiyon, bir konumu da bir nokta olarak okuruz.

## Kelimeler fonksiyondur

$m \ge 0$ olsun. $\mathbb{F}_2^m$'nin noktaları, bitlerden oluşan $x = (x_1, \dots, x_m)$ vektörleridir. $x$ noktasına, bitleri tam sayı olarak okuyarak,
$$ x_1 + 2 x_2 + 4 x_3 + \dots + 2^{m-1} x_m , $$ {#eq:rmc-order}
numarasını veririz. Bu, $2^m$ noktayı bir sıraya koyar. $m = 3$ için sıra $000, 100, 010, 110, 001, 101, 011, 111$'dir, dolayısıyla $x_m = 0$ olan noktalar önce gelir.

Uzunluğu $2^m$ olan bir $c$ kelimesinin her nokta için bir harfi vardır. Demek ki o, bir $c \colon \mathbb{F}_2^m \to \mathbb{F}_2$ fonksiyonudur ve $x$ noktasındaki harfi $c(x)$ ile gösteririz. Mantık bu fonksiyonlara Boole fonksiyonları der.

Bir $S \subseteq \{1, \dots, m\}$ kümesi için
$$ x_S = \prod_{i \in S} x_i , $$ {#eq:rmc-monomial}
ve $x_{\varnothing} = 1$ olsun. Bu tek terimlinin derecesi $|S|$'dir. Daha yüksek kuvvetler gerekmez, çünkü $x_i \in \mathbb{F}_2$ için $x_i^2 = x_i$'dir. $x_S$ fonksiyonunun değeri, ancak ve ancak her $i \in S$ için $x_i = 1$ olan noktalarda 1'dir. Bu noktalar, $2^{m - |S|}$ noktalı bir alt küp oluşturur (@fig:rmc-cube): bazı koordinatlar sabittir, ötekiler serbesttir.

::: figure fig:rmc-cube {fig=d5-rmc-cube width=0.95}
Üç değişkenli, derecesi en çok 2 olan yedi tek terimli. Her küpün dolu noktaları, tek terimlinin değerinin 1 olduğu noktalardır. Derecesi $s$ olan bir tek terimli, boyutu $3 - s$ olan bir alt küp verir: küpün tamamı, bir yüz ya da bir ayrıt.
:::

## Her fonksiyon bir polinomdur

::: proposition prop:rmc-polynomials ($\mathbb{F}_2^m$ üzerindeki fonksiyonlar polinomdur)
$m \ge 0$ olsun. Her $c \colon \mathbb{F}_2^m \to \mathbb{F}_2$ fonksiyonu için, her $S \subseteq \{1, \dots, m\}$ için bir tane olmak üzere, şu eşitliği sağlayan $a_S \in \mathbb{F}_2$ katsayıları vardır ve bunlar tek türlü belirlidir:
$$ c(x) = \sum_{S} a_S x_S \quad \text{şu değerlerin her biri için: } x \in \mathbb{F}_2^m . $$ {#eq:rmc-polynomial}
:::

::: proof
$b \in \mathbb{F}_2^m$ olsun. $\prod_{i=1}^{m} (x_i + b_i + 1)$ çarpımı $x = b$'de 1, öteki her noktada 0'dır. Çarpımı açın: $x_S$ tek terimlilerinin bir toplamıdır. Her $c$, bu çarpımların $c(b) = 1$ olan $b$ noktaları üzerinden toplamıdır, dolayısıyla her $c$ @eq:rmc-polynomial biçimindedir.

$2^m$ tane $S$ kümesi vardır, dolayısıyla katsayılar için $2^{2^m}$ seçim vardır. Fonksiyonların sayısı da $2^{2^m}$'dir. Her fonksiyon en az bir seçimden gelir, dolayısıyla tek bir seçimden gelir.
:::

::: lean prop:rmc-polynomials
:::

@eq:rmc-polynomial eşitliğinin sağ tarafı, her değişkende derecesi en çok 1 olan, [[multivariate-polynomial-ring|$m$ değişkenli bir polinomdur]]. Bu bölümde böyle bir polinoma indirgenmiş deriz. Demek ki uzunluğu $2^m$ olan bir kelimenin bir derecesi vardır; bu, indirgenmiş polinomunun derecesidir. Örneğin $00011110$ kelimesi $x_3 + x_1 x_2$'dir ve derecesi 2'dir.

@fig:rmc-opening içindeki 64 kelime, $m = 5$ için derecesi en çok 1 olan kelimelerdir.

::: check chk:rmc-opening
1. Uzunluğu 4 olan $0110$ kelimesini $x_1$ ve $x_2$'nin indirgenmiş bir polinomu olarak yazın.
2. Kaç tane $\mathbb{F}_2^5 \to \mathbb{F}_2$ fonksiyonu vardır ve bunların kaçı @fig:rmc-opening içindeki kelimelerdendir?
3. $x_1 x_3 x_4$, $\mathbb{F}_2^5$'in kaç noktasında 1'e eşittir?
:::
