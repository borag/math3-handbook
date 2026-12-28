---
title: Tek yönlü fonksiyonlar
source: content/C9-cryptography/02-pseudorandomness/02-owfn-one-way.md
source_hash: "214ee19f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$1019$ ile $1031$'i kâğıt kalemle çarpın: bu bir dakika sürer ve $1\,050\,589$ verir. Şimdi aynı kalemle $1\,050\,589$'un iki çarpanını bulun. 512 bitlik iki rastgele asal için birinci iş bir bilgisayarda yaklaşık $2^{18}$ bit işlemi tutar. İkincisini herkese açık olarak yapan hiç kimse yok. Birçok iş bu biçimdedir. Bu biçime, bir saldırgan ve girdiler üzerinde bir dağılımla birlikte, bir ad veriyoruz.

::: definition def:owfn-one-way (Tek yönlü fonksiyon)
$f : \{0, 1\}^* \to \{0, 1\}^*$ polinom zamanlı deterministik bir algoritmayla hesaplansın. Ters çevirme oyunu şöyle ilerler. $\mathcal{C}$, $x \leftarrow \{0, 1\}^\lambda$ çeker ve $1^\lambda$ ile $y = f(x)$ gönderir. $\mathcal{A}$ saldırganı $f$'yi bilir, $1^\lambda$ ile $y$'yi görür ve bir $x'$ kelimesi gönderir. $f(x') = y$ ise kazanır. Her verimli $\mathcal{A}$ saldırganı için
$$ \Pr[\mathcal{A} \text{ kazanır}] = \Pr[f(\mathcal{A}(1^\lambda, f(x))) = f(x)] $$ {#eq:owfn-one-way}
ihmal edilebilirse, $f$'ye **tek yönlü fonksiyon** (one-way function) denir.

Bir fonksiyon ailesi de aynı biçimde işler. Verimli bir $\mathrm{Gen}(1^\lambda)$ algoritması bir $i$ indisi çeker, ikinci bir algoritma da $D_i$ tanım kümesinden $x$'i çeker. $\mathcal{A}$, $1^\lambda$, $i$ ve $f_i(x)$'i görür ve $f_i(x') = f_i(x)$ olan herhangi bir $x' \in D_i$ ile kazanır.
:::

Tanımda üç nokta önemlidir. Girdi rastgeledir, bu yüzden fonksiyon yalnızca bazı girdiler için değil, ortalamada zordur. Saldırgan herhangi bir ters görüntü bulabilir, bu yüzden sabit bir fonksiyon, kimse *asıl* girdiyi bulamasa da, tek yönlü değildir. Ayrıca meydan okuyan, girdiyi onun $x$ çözümüyle birlikte çeker. @sec:secd-link-d12 kısmının sonu bu özellikleri istemişti.

Bir aile tek bir fonksiyon verir: iki algoritmanın rastgele bitlerini girdi olarak kullanın ve $(i, f_i(x))$ çıktısını verin. Verilen bir çıktı için böyle bitler bulan kişi bir $x'$ ters görüntüsü de bulur. Bu yüzden sonuçları bir fonksiyon için ifade eder, aileler için de kullanırız.

::: definition def:owfn-one-way-permutation (Tek yönlü permütasyon)
Her $\lambda$ için $\{0, 1\}^\lambda$ kümesini kendi üzerine birebir örten olarak gönderen tek yönlü bir $f$ fonksiyonuna **tek yönlü permütasyon** (one-way permutation) denir. Her $f_i$, $D_i$'den kendi üzerine birebir örten bir dönüşümse ve $x$, $D_i$ üzerinde düzgün dağılmışsa, tek yönlü bir aile için de bu ad kullanılır.
:::

Tek yönlü bir permütasyonda ters görüntü tektir ve $x$ düzgün dağılımlıysa $f(x)$ de öyledir. Bu iki olgu @sec:owfn-generators kısmındaki ispatları kısaltır. Kullanımda olan adayların hepsi sayı teorisinden gelir.

| Fonksiyon | Kolay yön | Zor yön | Permütasyon |
| --- | --- | --- | --- |
| $(p, q) \mapsto pq$, $\lambda$ bitlik rastgele asallar için | bir çarpma | çarpanlara ayırma | hayır |
| $x \mapsto x^2 \bmod N$, $N = pq$ | bir çarpma | $N$ modülünde karekökler | evet, kareler üzerinde |
| $x \mapsto g^x \bmod p$, $g$ bir ilkel kök | @alg:zn-power-mod | @def:ord-index ile tanımlanan indeks | evet, $\{1, \ldots, p - 1\}$ üzerinde |

Son satır bir permütasyondur, çünkü $1 \le x \le p - 1$ için $g^x$, $\{1, \ldots, p - 1\}$ içindeki her değeri bir kez alır (@thm:ord-primitive-p). İkinci satır, asallar üzerinde bir koşul gerektirir.

::: proposition prop:owfn-squares (Kare alma, kareleri permüte eder)
$p \equiv q \equiv 3 \pmod 4$ olan farklı $p$ ve $q$ asalları için $N = pq$ olsun ve $Q_N$, $N$ modülünde tersinir elemanların karelerinin kümesi olsun. $Q_N$'nin her elemanının $N$ modülünde tam dört karekökü vardır ve bunların tek bir tanesi $Q_N$ içindedir. Bu yüzden $x \mapsto x^2$, $Q_N$'den kendi üzerine birebir örten bir dönüşümdür.
:::

::: proof
$d \in Q_N$ olsun. @prop:qres-mod-n-count gereğince $d$'nin dört karekökü vardır. Bunlar $p$ ve $q$ modülünde, işaretlerin dört seçiminin hepsiyle, $(\pm a, \pm b)$ ikilileridir. Euler ölçütü gereğince $-1$, $p$ modülünde bir kare değildir, çünkü $(p - 1)/2$ tek sayıdır. Bu yüzden $a$ ile $-a$'nın tek bir tanesi $p$ modülünde karedir ve aynı biçimde $b$ ile $-b$'nin tek bir tanesi $q$ modülünde karedir. Çin kalan teoremi gereğince, tersinir bir eleman ancak ve ancak hem $p$ hem $q$ modülünde kare ise $N$ modülünde karedir. Bu yüzden dört kökün bir tanesi $Q_N$ içindedir. O hâlde dönüşüm örtendir ve birebirdir.
:::

İki yön arasındaki fark ne kadar büyüktür? @fig:owfn-one-way bu ikisini kare alma için karşılaştırır. $N$ modülünde karekök bulmanın bilinen en iyi yolu $N$'yi çarpanlarına ayırmaktır ve Bölüm 5 bunun bir rastlantı olmadığını gösterir: kökler çarpanları verir. Üstteki eğri, sayı cismi eleği için bir tahmindir, teorem değildir [@katzlindell2020, Bölüm 10].

::: figure fig:owfn-one-way {fig=c9-owfn-one-way width=0.86}
Adım sayısının 2 tabanında logaritması, $N$'nin $n$ bit sayısına göre. Alttaki eğri $2n^2$'dir, yani okulda öğretilen yöntemle bir çarpma ve bir indirgemedir. Üstteki eğri, çarpanlara ayırmanın, düşük mertebeli çarpanı yazılmamış, sezgisel $\exp\bigl((64/9)^{1/3} (\ln N)^{1/3} (\ln \ln N)^{2/3}\bigr)$ maliyetidir.
:::

1024 bitten 2048 bite geçince kolay yönün maliyeti 4 katına çıkar. Zor yön yaklaşık $2^{87}$ adımdan yaklaşık $2^{117}$ adıma çıkar. Kullanıcı $n$'yi, bir taraf ucuz, diğer taraf erişilmez olacak şekilde seçer.

Hiçbir adayın tek yönlü olduğu ispatlanmamıştır; nedeni şudur. $y$ ve bir $u$ kelimesi verildiğinde, $u$ ile başlayan bir $x \in \{0, 1\}^\lambda$ için $f(x) = y$ olur mu? Bu soru, sertifikası $x$ olmak üzere, NP'dedir. $\mathrm{P} = \mathrm{NP}$ ise bir saldırgan bu soruyu polinom zamanda cevaplar ve $\lambda$ soruyla, bit bit, bir ters görüntü bulur. Demek ki $\mathrm{P} = \mathrm{NP}$ ise hiçbir tek yönlü fonksiyon yoktur. Öbür yön açıktır: $\mathrm{P} \ne \mathrm{NP}$ en kötü durumdan söz eder, tek yönlü fonksiyonlar ise ortalamada zorluk gerektirir.

Tanım, her verimli saldırganın neredeyse her zaman başarısız olmasını ister. Daha zayıf bir isteğe inanmak çoğu zaman daha kolaydır. $\lambda$ bitlik, asal olması gerekmeyen iki rastgele sayının çarpımını alın. Böyle birçok çarpımı çarpanlarına ayırmak kolaydır. Ama iki sayının ikisi de $1/\lambda^2$ mertebesinde bir olasılıkla asaldır, bu yüzden asalların çarpımları zorsa her saldırgan en az yaklaşık bu olasılıkla başarısız olur. Tekrar bunu tam güce dönüştürür.

::: proposition prop:owfn-weak-strong (Zayıf tek yönlü fonksiyonlar güçlülerini verir)
$f$ polinom zamanlı deterministik bir algoritmayla hesaplansın ve $p$, değerleri pozitif tam sayılar olan bir polinom olsun. Her verimli $\mathcal{A}$ için @eq:owfn-one-way olasılığının bütün büyük $\lambda$ değerlerinde en çok $1 - 1/p(\lambda)$ olduğunu varsayalım. $t = \lambda\, p(\lambda)$ diyelim. O zaman
$$ g(x_1, \ldots, x_t) = (f(x_1), \ldots, f(x_t)), \qquad x_i \in \{0, 1\}^\lambda \text{ bağımsız}, $$
tek yönlü bir fonksiyondur.
:::

Bu sonucu hiçbir yerde kullanmıyoruz ve metin onu ispatsız ifade ediyor. $g$'ye karşı bir saldırgan $t$ parçayı birbirinden bağımsız olarak ele almak zorunda değildir, bu yüzden $(1 - 1/p)^t$ sınırı hemen çıkmaz. @exr:owfn-weak-strong tam ispatı ister ve bir ipucu verir; ispat [@goldreich2001, Kısım 2.3] içinde de vardır.

::: pitfall pit:owfn-hides (Tek yönlü olmak, girdinin gizli olması demek değildir)
Tek yönlü bir fonksiyon, girdisinin büyük bir kısmını gösterebilir. $h$ tek yönlüyse, yarıları aynı uzunlukta olan $f(x_1, x_2) = (x_1, h(x_2))$ de tek yönlüdür ve girdinin yarısını yazar. Bu yüzden $x$'i $f(x)$ olarak şifrelemek güvenli değildir. Sonraki kısım gizli olan bir bit bulur.
:::

::: check chk:owfn-one-way
1. $x$ ile aynı uzunlukta, sıfırlardan oluşan kelime olan $f(x) = 0^{\lvert x \rvert}$ tek yönlü müdür?
2. $77 = 7 \cdot 11$ modülünde $4$'ün dört karekökünü ve bunlardan kendisi de kare olanı bulun.
3. Bir saldırgan her $\lambda$ için $f$'nin tersini $2^{-20}$ olasılıkla buluyor. $f$ tek yönlü müdür?
:::
