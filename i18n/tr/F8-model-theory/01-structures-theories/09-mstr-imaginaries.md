---
title: Eleman olarak kümeler
source: content/F8-model-theory/01-structures-theories/09-mstr-imaginaries.md
source_hash: "7fcda48f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir düzlemin orijinden geçen bir doğrusu, noktalardan oluşan bir kümedir. Projektif geometride aynı doğru, yeni bir uzayın bir noktasıdır. Model teorisi bu değişikliği sık sık yapar: bir denklik bağıntısının bir sınıfı bir eleman olur. Bu kısım bir yapıya bu elemanları ekler ve onlara ihtiyaç olup olmadığını sorar.

## Nokta olarak doğrular

::: example ex:mstr-lines (Orijinden geçen doğrular)
$K$, $+$ ve $\cdot$ sembollerinin bulunduğu dilde bir cisim olsun. $K^2$ içindeki $x = (x_1, x_2)$ ve $y = (y_1, y_2)$ ikilileri için şu formülü alalım:
$$ \varepsilon(x, y) = \exists t \, (t \neq 0 \wedge y_1 = t \cdot x_1 \wedge y_2 = t \cdot x_2) . $$
Bu bir denklik bağıntısıdır. $(0, 0)$'ın sınıfının bir elemanı vardır. Başka herhangi bir $x$ ikilisinin sınıfı, orijin ile $x$'ten geçen doğrunun orijin çıkarılmış hâlidir. $K = \mathbb{F}_3$ için $(0, 0)$'dan farklı 8 ikili vardır, her doğruda bunlardan 2 tane bulunur, demek ki 4 doğru vardır. @fig:mstr-imaginary içinde her sınıf yeni bir nokta olur.
:::

::: figure fig:mstr-imaginary {fig=f8-mstr-imaginary width=0.95}
Altta: $\mathbb{F}_3$ üzerinde sıfırdan farklı 8 ikili. Bir doğrunun ikililerinin şekli aynıdır; dolu olanlar $(1, m)$ ve $(0, 1)$ ikilileridir. Üstte: her doğru için bir tane olmak üzere yeni noktalar türü. $\pi_E$ dönüşümü bir ikiliyi doğrusuna gönderir. $(0, 0)$'ın sınıfı gösterilmemiştir.
:::

## Bütün sınıfların bulunduğu bir yapı

$T$ bir $\mathcal{L}$-cümleleri kümesi olsun. $x$ ve $y$, herhangi bir $n \geq 1$ için sıralı $n$-liler olmak üzere, $T$'nin her modelinde sıralı $n$-liler üzerinde bir denklik bağıntısı tanımlayan bütün parametresiz $\varepsilon(x, y)$ $\mathcal{L}$-formüllerini alın. $\mathcal{E}$ bu formüllerin kümesi olsun. $\varepsilon$'un bağıntısı için $E$, $a$'nın sınıfı için $a/E$ yazarız. Bir $\mathfrak{M}$ yapısı için $T = \operatorname{Th}(\mathfrak{M})$ alın. $\mathfrak{M}$, $T$'nin bir modeliyse iki seçim de $M$'nin sıralıları üzerinde aynı $E$ bağıntılarını verir. $\varepsilon$, $\mathfrak{M}$ içinde bir denklik bağıntısı tanımlıyor ama $T$'nin en az bir modelinde tanımlamıyorsa, onun yerine “$\varepsilon$ bir denklik bağıntısı tanımlar ve $\varepsilon(x, y)$, ya da tanımlamaz ve $x = y$” formülünü koyun.

F2'deki yapıların bir evreni vardır. Bu yüzden bütün sınıfları aynı evrene koyar ve her çeşidi, *tür* dediğimiz bir yüklemle işaretleriz. Birçok kitap bunun yerine birkaç evreni olan yapılar kullanır.

::: definition def:mstr-eq (Sanal elemanlar)
$\mathcal{L}^{\mathrm{eq}}$ dili, $\mathcal{L}$'ye yeni bir tekli $P$ yüklemi ve sıralı $n$-liler üzerindeki her $E \in \mathcal{E}$ için yeni bir tekli $P_E$ yüklemi ile yeni bir $n$-li $\pi_E$ fonksiyon sembolü eklenerek elde edilir. $T$'nin bir $\mathfrak{M}$ modeli için $\mathfrak{M}^{\mathrm{eq}}$ şu $\mathcal{L}^{\mathrm{eq}}$-yapısı olsun.

1. Evren, $M$'nin ve bütün $E \in \mathcal{E}$ için $M^n / E$ kümelerinin ayrık birleşimidir.
2. $P$, $M$'dir; $P_E$ de $M^n / E$'dir. $a \in M^n$ için $\pi_E(a) = a / E$ olur.
3. $\mathcal{L}$'nin sembolleri $M$ üzerinde $\mathfrak{M}$ içindekiyle aynı anlamı taşır.
4. Argümanlardan en az biri $M$ içinde değilse $\mathcal{L}$'nin bir bağıntı sembolü yanlıştır, $\mathcal{L}$'nin bir fonksiyon sembolü ya da $\pi_E$ ise birinci argümanını döndürür.

$M$'nin elemanlarına *gerçek* denir. $\mathfrak{M}$'nin bir **sanal eleman**ı (imaginary element), $\mathfrak{M}^{\mathrm{eq}}$'nun bir $a / E$ elemanıdır.
:::

$T^{\mathrm{eq}}$, şunları söyleyen $\mathcal{L}^{\mathrm{eq}}$-cümlelerinin kümesi olsun.

- $P$ boş değildir, $\mathcal{L}$'nin fonksiyonları altında kapalıdır ve sabitleri içerir. $T$'nin aksiyomları, bütün niceleyiciler $P$'ye kısıtlandığında doğrudur.
- $P$ ve $P_E$ kümeleri ikişer ikişer ayrıktır.
- $\pi_E$, $P^n$'yi $P_E$ üzerine götürür. $P$ içindeki $x, y$ için $\pi_E(x) = \pi_E(y)$ ancak ve ancak, niceleyiciler $P$'ye kısıtlandığında, $\varepsilon(x, y)$ geçerliyse geçerlidir.
- Kural 4 geçerlidir.

$\mathfrak{M}$, $T$'nin bir modeliyse $\mathfrak{M}^{\mathrm{eq}}$, $T^{\mathrm{eq}}$'nun bir modelidir. Tersine, $\mathfrak{K}$, $T^{\mathrm{eq}}$'nun bir modeli olsun. $P$'nin elemanları $T$'nin bir $\mathfrak{N}$ modelini, $\mathfrak{K}$'nin *gerçek kısmını* oluşturur ve $P_E$ içindeki elemanlar $N^n / E$ içindeki sınıflara karşılık gelir. Demek ki $\mathfrak{K}$, yeniden adlandırma farkıyla, $\mathfrak{N}^{\mathrm{eq}}$ ile, varsa, hiçbir türde bulunmayan başka elemanlardan oluşur. Kompaktlık gereğince hiçbir aksiyom bunları yasaklayamaz, çünkü $\mathcal{E}$ sonsuzdur. Sıradaki ispat, hiçbir formülün onları kullanamayacağını gösterir.

::: proposition prop:mstr-eq-formulas (Sınıflar üzerindeki formüller, temsilciler üzerindeki formüllerdir)
$\varphi(z_1, \dots, z_k)$ bir $\mathcal{L}^{\mathrm{eq}}$-formülü olsun ve her $i$ için, $E_i$ sıralı $n_i$-liler üzerinde olmak üzere, bir $P_{E_i}$ türü seçin. O zaman, $x_i$ sıralı $n_i$-li olmak üzere, bir $\varphi^*(x_1, \dots, x_k)$ $\mathcal{L}$-formülü vardır öyle ki $T^{\mathrm{eq}}$'nun gerçek kısmı $\mathfrak{N}$ olan her $\mathfrak{K}$ modeli ve bütün $x_i \in N^{n_i}$ için
$$ \mathfrak{K} \models \varphi(\pi_{E_1}(x_1), \dots, \pi_{E_k}(x_k)) \iff \mathfrak{N} \models \varphi^*(x_1, \dots, x_k) . $$
$z_i$'lerin bazıları $P$ türündeyse de aynısı geçerlidir. O zaman $x_i$ bir değişkendir ve $\pi_{E_i}(x_i)$'nin yerini alır.
:::

::: proof
Niceleyiciler ekleyerek, $\varphi$ içindeki her atomik formülün $z = z'$, $c = z$, $P(z)$, $P_E(z)$, $R(z, z', \dots)$ ya da $f(z, z', \dots) = z''$ biçimlerinden birinde olduğunu varsayabiliriz; burada $f$, $\mathcal{L}$ içindedir ya da bir $\pi_E$'dir. Örneğin $R(f(z))$, $\exists z' \, (f(z) = z' \wedge R(z'))$ olur. $F$; $P$'yi, seçilen türleri ve $P_E$ ya da $\pi_E$'nin $\varphi$ içinde geçtiği bütün $P_E$'leri içeren sonlu bir türler kümesi olsun. $\mathfrak{K}$'nin bir elemanı $F$'nin hiçbir türünde değilse ona *dışarıda* diyelim. Dışarıda sonsuz sayıda eleman vardır, çünkü $\mathcal{E}$ sonsuzdur ve her türün bir elemanı vardır.

Bazı değişkenlerin bir *konumu*, her biri için $F$'nin hangi türünde olduğunu ya da dışarıda olduğunu, ayrıca dışarıdaki değişkenlerden hangilerinin eşit olduğunu söyler. Şunu öne sürüyoruz: $\varphi$'nin her $\psi$ alt formülü ve değişkenlerinin her konumu için, $\psi$'ye karar veren bir $\psi^*$ $\mathcal{L}$-formülü vardır. Bunun değişkenleri, $\psi$'nin dışarıda olmayan değişkenlerinin temsilcileridir. Bu konumdaki elemanlar için $\psi$, $\mathfrak{K}$ içinde ancak ve ancak $\psi^*$ temsilciler için $\mathfrak{N}$ içinde doğruysa doğrudur. Önerme, dışarıda değişkenin bulunmadığı $\psi = \varphi$ durumudur. $\psi$ üzerinde tümevarım yaparız. Atomik $\psi$ için konum geriye şu durumları bırakır.

- Aynı $P_E$ türünde $z = z'$, $\varepsilon(x, x')$ olur; $P$ içinde ise olduğu gibi kalır. Türler farklıysa ya da iki değişkenden biri dışarıdaysa yanlıştır. Dışarıdaki iki değişken için konum karar verir.
- $P(z)$ ve $P_E(z)$ formüllerine konum karar verir. $c = z$ formülü, $z$ $P$ içindeyse olduğu gibi kalır, değilse yanlıştır.
- $R(z, z', \dots)$, bütün değişkenler $P$ içindeyse olduğu gibi kalır, değilse yanlıştır.
- $f(z, z', \dots) = z''$, argümanlardan en az biri $P$ içinde değilse $z = z''$ formülüdür. Bütün argümanlar $P$ içinde olsun. $f$, $\mathcal{L}$ içindeyse formül, $z''$ $P$ içinde olduğunda olduğu gibi kalır, değilse yanlıştır. $f = \pi_E$ için formül, $z''$ $P_E$ içindeyse $\varepsilon((z, z', \dots), x'')$ olur, değilse yanlıştır.

“Doğru” ve “yanlış”, $\forall x \, (x = x)$ ve onun değillemesi olarak yazılır. Bağlaçlar için formülleri birleştiririz. Şimdi $\psi = \exists z \, \chi$ olsun. $z$ elemanının öbür değişkenlere göre konumu sonlu sayıda konumdan biridir. $F$'nin türlerinden birindedir, ya da dışarıdaki değişkenlerden birine eşittir, ya da dışarıdadır ve bunların hepsinden farklıdır. Demek ki $\psi^*$, bu konumlara ait $\chi^*$ formüllerinin tikel evetlemesidir; $z$ $F$'nin bir türündeyse formülün başında temsilcilerin bir sıralısı üzerinde bir $\exists x$ niceleyicisi bulunur. Son konum için niceleyici gerekmez, çünkü böyle bir eleman her zaman vardır ve $\chi^*$ ona bağlı değildir.
:::

Önermenin üç sonucu vardır.

- *$M$ üzerinde yeni yapı yoktur.* $\mathfrak{M}^{\mathrm{eq}}$ içinde tanımlanabilen, gerçek sıralılardan oluşan bir küme, parametre olarak sınıfların temsilcileri alınarak $\mathfrak{M}$ içinde tanımlanabilir.
- *$T$ tamsa $T^{\mathrm{eq}}$ tamdır.* Bir $\sigma$ cümlesi $\mathfrak{K}$ içinde ancak ve ancak $\sigma^*$ $\mathfrak{N}$ içinde doğruysa doğrudur ve $T$, $\sigma^*$'a karar verir.
- *$\mathfrak{M} \preccurlyeq \mathfrak{N}$ ise $a / E \mapsto a / E$, $\mathfrak{M}^{\mathrm{eq}}$'nun $\mathfrak{N}^{\mathrm{eq}}$ içine bir elemanter gömmesidir,* çünkü $\varphi^*$ ikisi için aynıdır.

Bir yorum, sıralılardan bir $E$ bağıntısının sınıflarına aynı geçişi yapar (@def:dfn-interpretation, @prop:dfn-interpretation-transfer). $T^{\mathrm{eq}}$ bunu bütün $E$'ler için aynı anda yapar.

Tanımlanabilir kümeler de eleman olur. $\varphi(x, w)$ bir $\mathcal{L}$-formülü olsun. $\varphi(x, w)$ ve $\varphi(x, w')$ aynı kümeyi tanımlıyorsa $w$ ve $w'$ sıralıları denktir. Bu bağıntı $\mathcal{E}$ içindedir ve $b$'nin sınıfı $\varphi(\mathfrak{M}, b)$ kümesinin yerini tutar.

## Kodlar

Düşey olmayan bir doğruyu $m$ eğimi belirler, $m$'yi de doğru belirler. Demek ki eski elemanların bir sıralısı bu işi görebilir.

::: definition def:mstr-elimination-imaginaries (Kodlar ve sanal elemanların elenmesi)
$e$, $\mathfrak{M}$'nin bir sanal elemanı olsun. $e$'nin bir *kodu*, $M$ içinde öyle bir sonlu $d$ sıralısıdır ki $\mathfrak{M}^{\mathrm{eq}}$ yapısında $e \in \operatorname{dcl}(d)$ olur ve $d$'nin her elemanı $\operatorname{dcl}(e)$ içindedir. $e \in \operatorname{dcl}(\emptyset)$ ise boş sıralı bir koddur.

$\mathfrak{M}$'nin her sanal elemanının bir kodu varsa $\mathfrak{M}$ yapısında **sanal elemanların elenmesi** (elimination of imaginaries) vardır. Bir teorinin her modelinde bu özellik varsa teoride sanal elemanların elenmesi vardır.
:::

::: lemma lem:mstr-codes (Kodlar için bir test)
$X \subseteq M^n$, $E \in \mathcal{E}$ için $a$'nın sınıfı ve $d \in M^m$ olsun. $d$, ancak ve ancak şu özellikte bir parametresiz $\psi(x, w)$ $\mathcal{L}$-formülü varsa $a / E$'nin bir kodudur: $\psi(\mathfrak{M}, w) = X$ olan tek $w \in M^m$ sıralısı $d$'dir.
:::

::: proof
$e = a / E$ olsun. $\psi$'nin verildiğini varsayalım. $\mathfrak{M}^{\mathrm{eq}}$ içinde $d$, bütün gerçek $x$ için $\psi(x, w)$ ve $\pi_E(x) = e$ formülleri denk olan tek gerçek $w$ sıralısıdır. Demek ki $d$'yi, parametresi $e$ olan bir formül belirler ve $d$'nin her elemanı $\operatorname{dcl}(e)$ içindedir. Ayrıca $e$, $\psi(x, d)$ sağlanan en az bir gerçek $x$ için $z = \pi_E(x)$ olan tek $z$'dir. Demek ki $e \in \operatorname{dcl}(d)$.

Tersine, $d$ bir kod olsun. $e$, $\theta(z, d)$'nin tek çözümü ve $d$, $\eta(w, e)$'nin $M^m$ içindeki tek çözümü olacak biçimde $\theta(z, w)$ ve $\eta(w, z)$ $\mathcal{L}^{\mathrm{eq}}$-formülleri vardır. @prop:mstr-eq-formulas gereğince, gerçek sıralılar üzerinde $\theta(\pi_E(x), w)$ ve $\eta(w, \pi_E(x))$ ile aynı şeyi söyleyen $\theta^*(x, w)$ ve $\eta^*(w, x)$ $\mathcal{L}$-formülleri vardır. $\psi(x, w)$, $\theta^*(x, w) \wedge \eta^*(w, x)$ olsun. $\theta^*(x, d)$ formülü $X$'i tanımlar ve $\eta^*(d, x)$ bütün $x \in X$ için doğrudur. Demek ki $\psi(\mathfrak{M}, d) = X$. $\psi(\mathfrak{M}, w) = X$ ise $\eta^*(w, a)$ doğrudur, dolayısıyla $w = d$ olur.
:::

::: example ex:mstr-codes-field (Bir cisimde kodlar)
$K$, $+$ ve $\cdot$ ile bir cisim olsun. $0$ ve $1$ elemanları parametresiz tanımlanabilirdir.

*Doğrular.* Orijinden geçen bir doğru, $(1, m)$ ya da $(0, 1)$ biçiminde tam olarak bir ikili içerir. Bu ikili, @ex:mstr-lines örneğindeki doğrunun bir kodudur. $\psi(x, w)$ formülü $w$'nin iki biçimden birinde olduğunu ve $\varepsilon(w, x)$'i söyler. $(0, 0)$'ın sınıfının bir kodu boş sıralıdır.

*Sırasız ikililer.* $E$, $(a, b)$'yi $(a, b)$ ve $(b, a)$ ile ilişkilendirsin. Sınıf, $\{a, b\}$ kümesinin yerini tutar. Kodu $d = (a + b, a \cdot b)$'dir; formül de $x_1 + x_2 = w_1$ ve $x_1 \cdot x_2 = w_2$ olduğunu söyleyen $\psi(x, w)$'dir. Gerçekten de $\psi(x, d)$, $(t - x_1)(t - x_2)$ ve $(t - a)(t - b)$ polinomlarının eşit olmasını gerektirir. Demek ki bunların kökleri, katlılıklarıyla birlikte, aynıdır ve $x$, $(a, b)$ ya da $(b, a)$'dır. $\psi(x, w)$ sınıfı tanımlıyorsa $(a, b)$ bir çözümdür ve $w = d$ olur. Bu akıl yürütme $a = b$ durumunu ve karakteristiği 2 olan cisimleri de kapsar.
:::

Demek ki bir cisimde ikililerin kodları vardır. Yapısız sonsuz bir kümede ise farklı iki elemandan oluşan ikililerin kodu yoktur.

::: proposition prop:mstr-pairs (Kodu olmayan bir ikili)
$M$, sembolsüz dilde sonsuz bir küme olsun ve $M$ içinde $a \neq b$ olsun. $E$, $M^2$ üzerinde ancak ve ancak $\{x_1, x_2\} = \{y_1, y_2\}$ ise $(x_1, x_2) E (y_1, y_2)$ olan bağıntı olsun. O zaman $(a, b)$'nin sınıfının kodu yoktur. Demek ki sonsuz kümelerin teorisinde sanal elemanların elenmesi yoktur.
:::

::: proof
Sınıf $X = \{(a, b), (b, a)\}$'dır. $d$'nin bir kod olduğunu varsayalım ve $\psi$, @lem:mstr-codes lemmasındaki formül olsun. Bir $\sigma \colon M \to M$ birebir örten dönüşümü bir otomorfizmadır, dolayısıyla $\psi(\mathfrak{M}, d)$'yi $\psi(\mathfrak{M}, \sigma(d))$ üzerine götürür. Demek ki $\sigma(X) = \psi(\mathfrak{M}, \sigma(d))$ olur. $\sigma(X) = X$ ise $\sigma(d) = d$ olur, çünkü $X$'i veren tek sıralı $d$'dir.

Önce $\sigma$, $a$ ile $b$'nin yerlerini değiştirsin ve bütün öbür noktaları sabit bıraksın. O zaman $\sigma(X) = X$, dolayısıyla $\sigma(d) = d$ olur ve ne $a$ ne de $b$, $d$'nin bir elemanıdır. Şimdi $a$'dan, $b$'den ve $d$'nin bütün elemanlarından farklı bir $c \in M$ seçin. $\tau$, $a$ ile $c$'nin yerlerini değiştirsin. O zaman $\tau(d) = d$, dolayısıyla $\tau(X) = X$ olur. Ama $\tau(X) = \{(c, b), (b, c)\}$'dir; bu bir çelişkidir. Akıl yürütme boş $d$ sıralısını da kapsar.
:::

Bölüm 5, cebirsel kapalı cisimlerde sanal elemanların elenmesi olduğunu ispatlar. Bölüm 10 ve 12 bu nedenle $T^{\mathrm{eq}}$ içinde çalışır: orada her tanımlanabilir kümenin bir kodu vardır.

::: check chk:mstr-imaginaries
1. $\mathcal{E}$'nin hangi elemanı $\mathfrak{M}^{\mathrm{eq}}$ içinde $M$'nin ikinci bir kopyasını verir?
2. $\mathbb{F}_5$ üzerindeki düzlemin orijinden geçen kaç doğrusu vardır? Kodlarını yazın.
3. $V$, $\mathbb{F}_3$ üzerinde sonsuz bir vektör uzayı ve $v \neq 0$ olsun. Hangi sıralılar $\{v, -v\}$'nin bir kodu olabilir? $x \mapsto -x$ otomorfizmasını kullanın.
:::
