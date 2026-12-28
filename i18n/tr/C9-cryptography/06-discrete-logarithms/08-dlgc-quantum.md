---
title: Kuantum saldırısı
source: content/C9-cryptography/06-discrete-logarithms/08-dlgc-quantum.md
source_hash: "db26208d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde şimdiye kadarki her saldırının süresi, $\log q$'nun her kuvvetinden daha hızlı büyür. Shor 1994'te, bir kuantum bilgisayarın ayrık logaritmaları polinom zamanda bulacağını gösterdi [@shor1997]. Bu kısım, yönteminin klasik yarısını gösterir. Bir ayrık logaritma, iki değişkenli bir fonksiyonun periyotlarında gizlidir ve periyotlar, logaritmanın okunabildiği bir kafes oluşturur. Kuantum yarısı kafesi bulur; onu yalnızca ifade ediyoruz.

## İki değişkenli bir fonksiyonun periyotları

$\mathbb{G}$, üreteci $g$ olan, asal $q$ mertebeli bir grup olsun ve $h = g^x$, logaritmasını istediğimiz eleman olsun. Şunu tanımlayın:
$$ f : \mathbb{Z}^2 \to \mathbb{G}, \qquad f(s, t) = g^s h^{-t} . $$ {#eq:dlgc-two-variables}
Herkes, $x$'i bilmeden, $g$ ve $h$'den $f$'yi her değer için $O(\log q)$ grup işlemiyle hesaplayabilir. $f(s, t) = g^{s - tx}$ olduğundan değer yalnızca $q$ modülünde $s - tx$'e bağlıdır. Bu yüzden $f$, $s - tx$'i sabit tutan adımlar boyunca sabittir ve bu adımlar $x$'i gizler.

::: proposition prop:dlgc-period-lattice (Periyot kafesi)
$g$'nin mertebesi asal $q$ olsun, $h = g^x$ olsun ve $f$, @eq:dlgc-two-variables dönüşümü olsun. Şunu koyun:
$$ L = \{ (s, t) \in \mathbb{Z}^2 : s \equiv t x \pmod q \} . $$

1. $\mathbb{Z}^2$ içindeki her $(s, t)$ ve $(s', t')$ için, ancak ve ancak $(s - s', t - t') \in L$ ise $f(s, t) = f(s', t')$ olur.
2. $L$, tabanı $(q, 0)$ ve $(x, 1)$ olan bir $\mathbb{Z}^2$ alt grubudur ve $\mathbb{Z}^2$ içindeki indeksi $q$'dur.
3. $(s, t) \in L$ ve $q \nmid t$ ise $x \equiv s t^{-1} \pmod q$ olur.
4. Her $(s, t) \in L$ için $cs + dt \equiv 0 \pmod q$ olan $(c, d) \in (\mathbb{Z}/q\mathbb{Z})^2$ ikilileri, $q$ tane $(c, -cx)$ ikilisidir. $c \ne 0$ olan böyle her ikili için $x \equiv -d c^{-1} \pmod q$ olur.
:::

::: proof
1. $f(s, t) = g^{s - tx}$ ve $f(s', t') = g^{s' - t'x}$ olur. $g$'nin mertebesi $q$ olduğundan $g$'nin iki kuvveti, ancak ve ancak üsleri $q$ modülünde denk ise eşittir. Demek ki değerler ancak ve ancak $(s - s') \equiv (t - t') x \pmod q$ ise eşittir; bu da $(s - s', t - t') \in L$ demektir.

2. $\phi(s, t) = (s - tx) \bmod q$ ile verilen $\phi : \mathbb{Z}^2 \to \mathbb{Z}/q\mathbb{Z}$ dönüşümü bir homomorfizmadır ve $L$ onun çekirdeğidir, bu yüzden $L$ bir alt gruptur. $\phi(s, 0) = s \bmod q$ olduğundan dönüşüm örtendir. Demek ki $\mathbb{Z}^2 / L \cong \mathbb{Z}/q\mathbb{Z}$ olur ve $L$'nin indeksi $q$'dur. $(q, 0)$ ve $(x, 1)$'in ikisi de $L$ içindedir. $(s, t) \in L$ ise bir $k$ tam sayısı için $s - tx = kq$ ve $(s, t) = k (q, 0) + t (x, 1)$ olur. Katsayılar tektir, çünkü ikinci koordinat $t$'yi, sonra da birincisi $k$'yi belirler. Bu yüzden iki vektör bir tabandır.

3. $s \equiv tx$ ise ve $t$, $q$ asalı modülünde tersinir ise $t^{-1}$ ile çarpın.

4. Bir $(c, d)$ ikilisi, $q$ modülünde $L$'nin tamamına ancak ve ancak iki taban vektörüne dik ise diktir. Birinci koşul $cq \equiv 0$'dır ve her zaman sağlanır. İkincisi $cx + d \equiv 0$, yani $d \equiv -cx$'tir. Bu, her $c \in \mathbb{Z}/q\mathbb{Z}$ için bir ikili verir. $c \ne 0$ ise $c$ tersinirdir ve $x \equiv -d c^{-1}$ olur.
:::

Madde 3 ve madde 4, $x$'i okumanın iki yolunu verir. Madde 3, $q \nmid t$ olan, sıfırdan farklı bir periyot gerektirir. Madde 4, dik ikililer kümesinden sıfırdan farklı bir ikili gerektirir; bu kümeye $L$'nin $q$ modülündeki duali denir. Shor'un yöntemi ikinci türden bilgiyi verir: dualden düzgün dağılımlı bir ikili. O zaman $1 - 1/q$ olasılıkla $c \ne 0$ olur.

::: example ex:dlgc-period-lattice (İndeksi 11 olan bir kafes)
2 sayısının 23 modülündeki mertebesi 11'dir, çünkü $2^{11} = 2048 = 89 \cdot 23 + 1$. $g = 2$ ve $h = 8 = 2^3$ alın; o zaman $x = 3$ olur. $f(5, 1) = 2^5 \cdot 8^{-1} = 4$ ve $f(8, 2) = 2^8 \cdot 8^{-2} = 2^2 = 4$ olur ve $(3, 1)$ farkı bir periyottur. Madde 3 gereğince bu, $x = 3 \cdot 1^{-1} = 3$ verir. Dual ikililer 11 modülünde $(c, -3c)$'dir, örneğin $(1, 8)$ ve $(2, 5)$. $(2, 5)$'ten madde 4, $x = -5 \cdot 2^{-1} = -5 \cdot 6 = -30 \equiv 3 \pmod{11}$ verir. @fig:dlgc-lattice kafesi gösterir.
:::

::: figure fig:dlgc-lattice {fig=c9-dlgc-lattice width=0.95}
23 modülünde $f(s, t) = 2^s \cdot 8^{-t}$'nin periyot kafesi; grubun mertebesi $q = 11$'dir ve $x = 3$'tür. Koyu noktalar, $f = 1$ olan periyotlardır: $t$ 1 arttıkça her satırda 3 birim sağa kayarlar. Oklar $(11, 0)$, $(3, 1)$ tabanıdır ve boyalı paralelkenarın alanı, $L$'nin indeksi olan $11$'dir. İçi boş iki noktada $f = 4$ değeri aynıdır ve farkları olan $(3, 1)$ bir periyottur.
:::

## Kuantum bilgisayar ne yapar

Klasik bir algoritma $f$'nin değerini hesaplayabilir, ama bir periyodu yalnızca iki değer çakıştığında görür ve @thm:dlgc-generic-bound gereğince genel bir algoritma bunun için yaklaşık $\sqrt{q}$ işlem gerektirir. Bir kuantum bilgisayar $f$'yi bütün $(s, t)$ ikililerinin bir süperpozisyonunda bir defada hesaplar ve bir Fourier dönüşümü gizli periyotları ölçülebilir bir örüntüye dönüştürür.

::: theorem thm:dlgc-shor (Shor algoritması, ispatsız)
Şu özelliğe sahip bir kuantum algoritması vardır. Bir $p$ asalı, $p$ modülünde bir $r$ ilkel kökü ve tersinir bir $y$ elemanı verildiğinde, $y$'nin $r$ tabanına göre indeksini en az pozitif bir sabit olan bir olasılıkla döndürür. Kuantum ve klasik adımları birlikte, çalışma süresi $\log p$ cinsinden polinomdur [@shor1997].
:::

Örnek grup için bu yeter. $g$'nin mertebesi $q$ ve $h = g^x$ ise iki çalıştırma $\log_r g$ ve $\log_r h$ değerlerini verir. O zaman $\log_r h \equiv x \log_r g \pmod{p - 1}$ olur ve $x$, @ex:dlgc-index-calculus örneğinin sonundaki bölmeyle bulunur.

Bu kısma uyan ideal biçimde, her çalıştırma $f$'yi bir süperpozisyonda bir kez hesaplar ve $L$'nin $q$ modülündeki duali üzerinde düzgün dağılan bir $(c, d)$ ikilisi döndürür. Gerisini @prop:dlgc-period-lattice önermesinin 4. maddesi yapar. İspat vermiyoruz, çünkü ispat, bu cildin kurmadığı kuantum hesaplama modelini gerektirir. Yöntem yalnızca $\mathbb{G}$'nin grup işlemini ve her elemanın tek bir kodlaması olduğunu kullanır, bu yüzden Bölüm 7'nin eğri gruplarına da uygulanır. Proos ve Zalka, adımları asal cisimler üzerindeki eğriler için ayrıntılı olarak hesapladı [@prooszalka2003]. Aynı düşünce, $N$ modülünde tersinir bir elemanın mertebesini bulur; böylece $N$'yi çarpanlarına ayırır ve Bölüm 5'in RSA problemini kırar.

Demek ki cildin bu kesimindeki iki problem de büyük bir kuantum bilgisayara yenik düşer. 2026 itibarıyla, algoritmayı @sec:dlgc-index-calculus kısmındaki boyutlarda çalıştırabilecek hiçbir kuantum bilgisayar kamuya açık olarak bilinmiyor. Bu, bir tarih hakkında bir olgudur. Bugün kaydedilen bir değişim, daha sonra yapılacak bir makineyle yine de kırılabilir; bu yüzden uzun yıllar gizli kalması gereken bir sırrın bu saldırıya karşı şimdiden korunması gerekir. Bölüm 11, bu amaçla yapılan standartları ele alır.

::: check chk:dlgc-quantum
@ex:dlgc-period-lattice içinde $(14, 1)$ bir periyot mudur? Shor'un yönteminin bir çalıştırılması $c = 4$ olan bir dual ikili döndürüyor. $d$ nedir ve @prop:dlgc-period-lattice önermesinin 4. maddesi ne verir?
:::
