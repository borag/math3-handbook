---
title: Kombinatoryal sınıflar
source: content/D2-combinatorics/07-symbolic-method/01-smb-classes.md
source_hash: "f66c25ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sayımın nesneleri bir büyüklükle gelir: bir ağacın düğüm sayısı, bir kelimenin uzunluğu, bir bölüntünün toplamı. Bu kısım, böyle ailelerin dilini belirler. Sonra ilk iki yapıyı, yani toplamı ve çarpımı, ve onları üreteç fonksiyonların toplamına ve çarpımına çeviren kuralı verir.

## Sınıflar ve üreteç fonksiyonları

::: definition def:smb-class (Kombinatoryal sınıf)
$\mathcal{A}$'dan $n \ge 0$ tam sayılarına giden bir $\alpha \mapsto \lvert \alpha \rvert$ büyüklük fonksiyonu olan ve her $\mathcal{A}_n = \{ \alpha \in \mathcal{A} : \lvert \alpha \rvert = n \}$ kümesi sonlu olan bir $\mathcal{A}$ kümesine **kombinatoryal sınıf** (combinatorial class) denir. Sayma dizisi $a_n = \lvert \mathcal{A}_n \rvert$'dir ve üreteç fonksiyonu şudur:
$$ A(x) = \sum_{\alpha \in \mathcal{A}} x^{\lvert \alpha \rvert} = \sum_{n \ge 0} a_n x^n . $$ {#eq:smb-class-gf}
:::

::: lean def:smb-class
:::

@eq:smb-class-gf içindeki iki toplam birbirine eşittir, çünkü $n$ büyüklüğündeki nesneler $a_n$ tane $x^n$ terimi verir. Birinci toplam bu bölümün bakış açısıdır: üreteç fonksiyon nesneler üzerinde bir toplamdır ve nesneler üzerindeki bir işlem toplamlar üzerinde bir işleme dönüşür. İki sınıf, aralarında büyüklüğü koruyan bir eşleme varsa izomorftur ve bu $\mathcal{A} \cong \mathcal{B}$ ile yazılır. İzomorf sınıfların sayma dizisi aynıdır, bu yüzden bir sayımda bir sınıfı izomorf bir sınıfla değiştirebiliriz.

İki küçük sınıf yapı taşlarıdır. Nötr sınıf $\mathcal{E}$'nin 0 büyüklüğünde tek bir nesnesi vardır, yani $E(x) = 1$. Atomik sınıf $\mathcal{Z}$'nin 1 büyüklüğünde tek bir nesnesi, yani bir atomu vardır, dolayısıyla $Z(x) = x$. Bir atom, bir ağacın düğümü, bir kelimenin harfi ya da bir tam sayının birimi olabilir. Atomları nokta ya da kutu olarak çizeriz.

## Toplam ve çarpım

::: definition def:smb-sum-product (Sınıfların toplamı ve çarpımı)
$\mathcal{A}$ ve $\mathcal{B}$ iki sınıf olsun.

1. $\mathcal{A} + \mathcal{B}$ toplamı, $\mathcal{A}$'nın bir kopyası ile $\mathcal{B}$'nin kesişmeyen bir kopyasının birleşimidir. Her nesne eski büyüklüğünü korur. Kopya olarak $\{1\} \times \mathcal{A}$ ve $\{2\} \times \mathcal{B}$ alınabilir.
2. $\mathcal{A} \times \mathcal{B}$ çarpımı, $\alpha \in \mathcal{A}$ ve $\beta \in \mathcal{B}$ olan $(\alpha, \beta)$ ikililerinin kümesidir. Büyüklüğü $\lvert (\alpha, \beta) \rvert = \lvert \alpha \rvert + \lvert \beta \rvert$ ile tanımlanır.
:::

::: lean def:smb-sum-product
:::

Toplamdaki kopyalar, sınıflar ortak nesneler içerdiğinde önem kazanır. Örneğin $\mathcal{Z} + \mathcal{Z}$ sınıfının 1 büyüklüğünde iki nesnesi vardır ve onu $\{0, 1\}$ alfabesi olarak okuyabiliriz. @fig:smb-sum-product içindeki resim bir çarpımı gösterir.

::: figure fig:smb-sum-product {fig=d2-smb-sum-product width=0.9}
İki sınıfın çarpımı. $\mathcal{A}$ sınıfının 1 büyüklüğünde bir, 2 büyüklüğünde iki nesnesi vardır ve bunlar tek renkle boyanmıştır. $\mathcal{B}$ sınıfının 1 büyüklüğünde bir, 3 büyüklüğünde bir nesnesi vardır ve bunlar başka bir renktedir. Izgara bütün ikilileri, her birinin $\lvert \alpha \rvert + \lvert \beta \rvert$ büyüklüğüyle gösterir ve 4 büyüklüğündeki ikililer kutu içine alınmıştır.
:::

::: theorem thm:smb-sum-product (Toplamlar ve çarpımlar) {lean="none: this library has the statement only for classes with finitely many objects, not for all classes"}
$\mathcal{A}$ ve $\mathcal{B}$, üreteç fonksiyonları $A(x)$ ve $B(x)$ olan sınıflar olsun. O zaman $\mathcal{A} + \mathcal{B}$ ve $\mathcal{A} \times \mathcal{B}$ birer sınıftır ve üreteç fonksiyonları $A(x) + B(x)$ ve $A(x) B(x)$'tir.
:::

::: proof
Toplamın $n$ büyüklüğündeki bir nesnesi, iki kopyadan birinin $n$ büyüklüğündeki bir nesnesidir. Bu yüzden bunlardan $a_n + b_n$ tane vardır ve bu sayı sonludur. $n$ büyüklüğündeki bir ikili, bir $0 \le k \le n$ için $k$ ve $n - k$ büyüklüklerindeki iki nesnenin ikilisidir. Bu yüzden bunlardan $\sum_{k=0}^{n} a_k b_{n-k}$ tane vardır. Bu, @eq:gf-convolution çarpma kuralına göre $A(x) B(x)$ içindeki $x^n$'nin katsayısıdır. @eq:smb-class-gf dilinde,
$$ \sum_{(\alpha, \beta)} x^{\lvert \alpha \rvert + \lvert \beta \rvert} = \sum_{\alpha} x^{\lvert \alpha \rvert} \sum_{\beta} x^{\lvert \beta \rvert} = A(x) B(x) . $$
:::

@fig:smb-sum-product içindeki ızgarada $A(x) = x + 2x^2$ ve $B(x) = x + x^3$ olduğundan $A(x) B(x) = x^2 + 2x^3 + x^4 + 2x^5$ olur ve ızgarada 4 büyüklüğünde tek bir ikili vardır.

Bir yapı, verilen sınıflardan yeni bir sınıf kurar. Yeni sınıfın sayma dizisi yalnızca verilen sınıfların sayma dizilerine bağlıysa ona **kabul edilebilir yapı** (admissible construction) deriz. @thm:smb-sum-product gereğince toplam ve çarpım kabul edilebilirdir ve üreteç fonksiyonlar üzerindeki işlemler toplam ve çarpımdır. Kabul edilebilir yapılar [sembolik yöntem]{.idx}in temelidir. Bir sınıfı saymak için onu $\mathcal{E}$ ve $\mathcal{Z}$'den başlayan kabul edilebilir yapılarla tanımlayın, sonra her yapının işlemini üreteç fonksiyonlara uygulayın. Sonraki kısımlar @fig:smb-opening içindeki yapıları birer birer ekler.

## Sabit uzunluklu kelimeler

$m$ harflik bir alfabe üzerindeki $k$ uzunluğundaki kelimeler, toplamında $m$ terim bulunan $(\mathcal{Z} + \dots + \mathcal{Z})^k$ çarpımını oluşturur, dolayısıyla üreteç fonksiyonları $(mx)^k$'dir. Bu, D1'deki çarpma ilkesidir. Aynı biçimde, bir ikili ağaç ile $\{0, 1\}$ üzerinde 2 uzunluğunda bir kelimenin ikililerinin üreteç fonksiyonu $4x^2 C(x)$'tir. Burada $C(x)$, Catalan sayılarının serisidir. Çarpımlar, parça sayısı sabit olan nesneler için işe yarar. Sonraki kısım herhangi bir sayıda parçaya izin verir.

::: check chk:smb-classes
1. $\mathcal{A}$ sınıfında her $n \ge 0$ için $n$ büyüklüğündeki nesneler $[n]$'nin alt kümeleridir. $A(x)$ nedir?
2. Madde 1'deki sınıf için $\mathcal{A} \times \mathcal{A}$ içindeki 5 büyüklüğündeki nesnelerin sayısını bulun.
3. $\{0, 1\}$ üzerindeki bütün sonlu kelimelerin kümesi, her kelimenin büyüklüğü 1 alınarak, bir kombinatoryal sınıf mıdır?
:::
