---
title: Dört kitapta tek resim
source: content/F6-category-theory/01-categories/01-cat-opening.md
source_hash: "e66c554d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, @fig:cat-opening içindeki dört paneli elemanlar yeniden yerine konarak tek tek okur. Sonra elemanları yeniden kaldırır ve geriye ne kaldığını sorar. Cevap, bir sonraki kısmın tanımıdır.

## Serbest grup

$S = \{a, b\}$ olsun ve $G = S_3$ olsun. $a$'yı $(1\,2)$ transpozisyonuna, $b$'yi $(1\,2\,3)$ devrine gönderin. A3, bu $f \colon S \to G$ fonksiyonunun tek bir $\varphi \colon F(S) \to G$ homomorfizmasına genişlediğini ispatladı (A3, @thm:pres-universal). Genişleme zorunludur. $a b^{-1} a$ gibi bir kelime $(1\,2)(1\,2\,3)^{-1}(1\,2)$ elemanına gitmek zorundadır, çünkü $\varphi$ çarpımları ve tersleri korur. A3'teki ispat, bu zorunlu değerin indirgenmiş kelimeler üzerinde iyi tanımlı olduğunu ve çarpımları koruduğunu gösterdi.

Resmin (a) paneli ifadeyi üç okla çizer. $S \to F(S)$ oku her harfi uzunluğu bir olan kelimeye gönderir. $f \colon S \to G$ oku verilmiştir. Kesikli $\varphi$ oku, var olan ve tek olan homomorfizmadır ve üçgen her $s \in S$ için $\varphi(s) = f(s)$ olduğunu söyler. İki çeşit ok görünür: kümeler arasındaki fonksiyonlar ve gruplar arasındaki homomorfizmalar. Bunu not ediyoruz ve Bölüm 6'da yeniden ele alacağız.

## Polinom halkası

$R = \mathbb{Z}$, $S = \mathbb{Z}/7$ olsun, $\psi \colon \mathbb{Z} \to \mathbb{Z}/7$ modülo $7$ indirgeme olsun ve $s = 3$ olsun. A4, sabitlerde $\psi$ ile uyuşan ve $x$'i $3$'e gönderen tek bir $\Phi \colon \mathbb{Z}[x] \to \mathbb{Z}/7$ halka homomorfizması olduğunu ispatladı (A4, @prop:pring-universal). Bu, $3$'teki değeri hesaplayıp ardından indirgemektir:
$$ \Phi(x^2 + 1) = 3^2 + 1 = 10 = 3 \text{, şu halkada: } \mathbb{Z}/7 . $$
Yine değer zorunludur. Bir halka homomorfizması toplamları ve çarpımları korur, bu yüzden $a_0 + a_1 x + \dots + a_m x^m$ üzerindeki değeri, sabitler ve $x$ üzerindeki değerleri bilindiği anda bilinir. (b) paneli ifadeyi bir üçgen olarak çizer: $\mathbb{Z} \to \mathbb{Z}[x]$ içerme dönüşümü, verilen $\psi$ ve kesikli $\Phi$ ile.

## Uzayların çarpımı

$Z = [0, 2\pi]$ ve $X = Y = \mathbb{R}$ olsun ve $\cos \colon Z \to X$ ile $\sin \colon Z \to Y$ sürekli dönüşümlerini alın. $t \mapsto (\cos t, \sin t)$ ikili dönüşümü $Z$'den $X \times Y$'ye gider ve birim çemberi çizer. G1, bir çarpıma giden bir dönüşümün ancak ve ancak koordinatları sürekli ise sürekli olduğunu ispatladı (G1, @thm:spq-product-universal). Yani ikili dönüşüm süreklidir. $p_1 \circ h = \cos$ ve $p_2 \circ h = \sin$ koşullarını sağlayan tek $h$ dönüşümü de odur, çünkü $X \times Y$'nin bir noktası iki koordinatıyla belirlenir. (c) paneli $h$'yi kesikli ok olarak çizer; $X \times Y$'den çıkan iki izdüşüm $p_1$ ve $p_2$ ile birlikte.

## En küçük üst sınır

$12$'nin bölenlerini bölünebilirliğe göre sıralayın: $a$, $c$'yi böldüğünde $a \le c$ olsun. $4$ ve $6$'nın en küçük üst sınırı $12$'dir, yani en küçük ortak katlarıdır. F1, en küçük üst sınırı iki koşulla tanımladı: bir üst sınırdır ve her üst sınırın altındadır (F1, @def:least-upper-bound). Bunu $a \vee b$ ile gösterin. İkinci koşul şunu söyler: $a \le c$ ve $b \le c$ ise $a \vee b \le c$ olur. (d) paneli $a \le c$ ve $b \le c$ bağıntılarını ok olarak, $a \vee b \le c$ bağıntısını kesikli ok olarak çizer. Burada iki eleman arasında en çok bir ok vardır, bu yüzden teklik kendiliğinden gelir ve yalnızca varlık bir şey söyler.

## Dört resmin ortak noktası

Her ifade aynı biçimdedir.

1. Bazı nesneler verilmiştir: bir küme ve bir grup, iki halka, üç uzay, bir kısmi sıralı kümenin üç elemanı.
2. Aralarındaki bazı oklar verilmiştir.
3. Sonra bir ok daha vardır ve üçgenleri uyumlu kılan tek ok odur.

Bu biçimi dört durum için bir kez söylemek için nesnelerin, aralarındaki okların ve iki oku uç uca koymanın bir yolunun bulunduğu bir ortama ihtiyacımız var. Ayrıca “üçgen uyuşur” kuralına da ihtiyacımız var; bu, resmin çevresinde dolaşmanın iki yolunun aynı oku vermesi demektir. Dört resme başka hiçbir şey girmez.

Okların ortak noktası nedir? Bir grup homomorfizması, bir halka homomorfizması, bir sürekli dönüşüm ve bir $a \le c$ bağıntısı farklı şeylerdir. Ama her durumda:

1. $X \to Y$ ve $Y \to Z$ olmak üzere iki ok, bir $X \to Z$ oku verir;
2. bu bileşke birleşmelidir;
3. her nesnenin kendisine giden ve onunla bileşke aldığınızda hiçbir şeyi değiştirmeyen bir oku vardır.

Dönüşümler için bu olgular, bileşkenin birleşme özelliği ve birim dönüşümdür. Bir kısmi sıralı küme için bunlar geçişkenlik ve yansımalılıktır. Bir sonraki kısım bu üç olguyu kategori tanımı olarak alır. Kategorilerin dilinde dört kesikli ok, tek bir kavramın, Bölüm 4'teki evrensel özelliğin, dört durumudur.

## Kitabın sorusu

Önceki kitaplardaki dört ispatın ayrıntıları farklıydı. Serbest grup için ispat indirgenmiş kelimelerle, polinom halkası için ispat katsayılarla çalıştı. Bu kitap, böyle bir ispatın hangi kısımlarının elemanlara, hangi kısımlarının yalnızca oklara bağlı olduğunu sorar.

Yalnızca oklara bağlı olan bir kısım bir kez ispatlanabilir ve her kategoride kullanılabilir. İşte Bölüm 4'ün Yoneda lemması ile ispatladığı ilk örnek. Aynı evrensel özelliğe sahip iki nesne alın; örneğin her ikisi de $S$ üzerindeki serbest grubun ifadesini sağlayan iki grup. O zaman aralarında verilen oklarla uyumlu tek bir izomorfizma vardır. Bu tek ispat serbest grupları, polinom halkalarını, uzayların çarpımlarını ve en küçük üst sınırları kapsar.

Bedeli yeni bir alışkanlıktır. Bir ok her zaman bir fonksiyon değildir ve bir nesnenin elemanları olması gerekmez. Bir kısmi sıralı kümenin kategorisinde bir ok, $a \le c$ olgusudur. Bir grubun kategorisinde tek bir nesne vardır ve bir ok, grubun bir elemanıdır. @sec:cat-small içindeki örnekler bu durumları somutlaştırır.

::: check chk:cat-opening
1. \(a) panelinde $\varphi(a b)$, $\{1, 2, 3\}$ üzerinde bir permütasyon olarak nedir?
2. \(b) panelinde $\Phi(x^3 + 2x)$, $\mathbb{Z}/7$ içinde nedir?
3. \(d) panelinde, $12$'nin bölenlerinde $a = 2$ ve $b = 3$ için $a \vee b$ nedir ve hangi $c$ elemanları $a \le c$ ve $b \le c$ koşullarını sağlar?
:::
