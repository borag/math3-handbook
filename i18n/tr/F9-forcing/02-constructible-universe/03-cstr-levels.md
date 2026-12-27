---
title: L'nin aşamaları
source: content/F9-forcing/02-constructible-universe/03-cstr-levels.md
source_hash: "8788afeb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V_\alpha$ hiyerarşisi kuvvet kümesini yineler. Biz bunun yerine tanımlanabilir kuvvet kümesini yineliyoruz. İlk aşamalar şunlardır:
$$ L_0 = \emptyset, \quad L_1 = \{0\}, \quad L_2 = \{0, 1\}, \quad L_3 = \{0, 1, \{1\}, 2\} , $$
ve bunlar sonlu ve geçişkendir. Bu yüzden @prop:cstr-def-finite gereğince hiçbir şey kaybolmaz: $L_4$'ün $2^4 = 16$ elemanı, $L_5$'in $2^{16} = 65536$ elemanı vardır. İki hiyerarşi buraya kadar eşittir.

::: definition def:cstr-l (İnşa edilebilir evren)
Ordinaller üzerinde özyinelemeyle şunları tanımlarız:
$$ L_0 = \emptyset, \qquad L_{\alpha + 1} = \operatorname{Def}(L_\alpha), \qquad L_\lambda = \bigcup_{\alpha < \lambda} L_\alpha \ \text{ limit ordinal için: } \lambda . $$
$\mathbf{L} = \bigcup_{\alpha \in \mathbf{Ord}} L_\alpha$ sınıfına **inşa edilebilir evren** (constructible universe) denir. $\mathbf{L}$'deki bir kümeye *Gödel anlamında inşa edilebilir* denir.
:::

Geometride, yerel kapalı kümelerin birleşimleri için başka bir inşa edilebilir küme kavramı vardır ve bunun buradaki kavramla hiçbir ilişkisi yoktur. Bu ciltte sözcük her zaman “$\mathbf{L}$'de” anlamına gelir.

$x \in \mathbf{L}$ kümesinin *inşa mertebesi*, $x \in L_{\alpha + 1}$ olan en küçük $\alpha$'dır. $x \in L_\beta$ olan en küçük $\beta$ her zaman bir ardıldır, çünkü limit aşamaları birleşimdir.

@fig:cstr-two-cones iki hiyerarşiyi karşılaştırır.

::: figure fig:cstr-two-cones {fig=f9-cstr-two-cones width=0.8}
Aynı ordinal ekseni üzerinde $\mathbf{V}$'nin konisi ve $\mathbf{L}$'nin konisi. $\omega$'ya kadar aşamalar aynıdır. $\omega$'nın üstünde $L_\alpha$ aşaması $V_\alpha$'nın bir parçasıdır. Her ikisi de aynı ordinalleri içerir. İki koninin eşit olması mümkündür.
:::

::: proposition prop:cstr-levels (Aşamaların özellikleri)
ZF, bütün $\alpha$ ve $\beta$ ordinalleri için şunları ispatlar:

1. $L_\alpha$ geçişkendir ve $L_\beta \subseteq L_\alpha$ kapsaması $\beta \le \alpha$ için geçerlidir;
2. $L_\alpha \cap \mathbf{Ord} = \alpha$'dır ve $L_\alpha$ ile $\alpha$, $L_{\alpha + 1}$'in elemanlarıdır;
3. $L_\alpha \subseteq V_\alpha$'dır ve $L_n = V_n$ eşitliği her $n \le \omega$ için geçerlidir;
4. $|L_\alpha| = |\alpha|$ eşitliği her sonsuz $\alpha$ için geçerlidir.
:::

::: proof
*Madde 1.* $\alpha$ üzerinde tümevarım kullanırız. $\alpha = 0$ durumu açıktır. $L_\alpha$ geçişkense, @prop:cstr-def-basic içindeki madde 4 gereğince $L_\alpha \subseteq \operatorname{Def}(L_\alpha) = L_{\alpha + 1}$ olur ve $L_{\alpha + 1}$ geçişkendir. $\beta \le \alpha$ olan bir $L_\beta$ aşaması $L_\alpha$'nın bir alt kümesidir, dolayısıyla $L_{\alpha + 1}$'in de alt kümesidir. Bir limit $\lambda$ için $L_\lambda$ kümesi geçişken kümelerin bir birleşimidir, bu yüzden geçişkendir ve daha önceki her aşamayı içerir.

*Madde 2.* $L_\alpha \cap \mathbf{Ord} = \alpha$ olduğunu tümevarımla gösteririz. Bu, $0$ için açıktır ve birleşimlerde korunur. $\alpha$ için geçerli olduğunu varsayalım. Bir $\gamma \in L_{\alpha + 1}$ ordinali $L_\alpha$'nın bir alt kümesidir. Elemanları ordinaldir, bu yüzden $\gamma \subseteq \alpha$ ve $\gamma \le \alpha$ olur. Bu, $L_{\alpha + 1} \cap \mathbf{Ord} \subseteq \alpha + 1$ verir. Öbür kapsama için elimizde $\alpha \subseteq L_\alpha \subseteq L_{\alpha + 1}$ vardır ve $\alpha \in L_{\alpha + 1}$ olduğunu göstermeliyiz. “$x$ bir ordinaldir” formülü $\Delta_0$'dır (@prop:absm-basic-notions) ve $L_\alpha$ geçişkendir. Bu yüzden şu geçerlidir:
$$ \alpha = \{x \in L_\alpha : (L_\alpha, \in) \models x \text{ bir ordinaldir}\} \in \operatorname{Def}(L_\alpha) . $$
Ayrıca @prop:cstr-def-basic içindeki madde 1 gereğince $L_\alpha \in \operatorname{Def}(L_\alpha)$ olur.

*Madde 3.* İlk iddia, $\operatorname{Def}(L_\alpha) \subseteq \mathcal{P}(L_\alpha) \subseteq \mathcal{P}(V_\alpha)$ ile yapılan bir tümevarımdır. $n < \omega$ için $V_n$ kümesi sonludur ve @prop:cstr-def-finite gereğince $L_{n+1} = \operatorname{Def}(V_n) = \mathcal{P}(V_n) = V_{n+1}$ olur. Birleşim $L_\omega = V_\omega$ verir.

*Madde 4.* Madde 2 gereğince $\alpha \subseteq L_\alpha$, dolayısıyla $|\alpha| \le |L_\alpha|$ olur. Öbür yön için, büyüklüğü en çok $|\alpha|$ olan $|\alpha|$ tane kümenin birleşiminin büyüklüğünün en çok $|\alpha|$ olduğunu söyleyemeyiz, çünkü bu, seçim aksiyomunu kullanır. Dönüşümleri sabit bir tariften birbiri ardına kurarız.

$\kappa = |\alpha|$ olsun. $\kappa$'dan $\alpha$'ya birebir örten bir $g$ fonksiyonunu sabit tutalım. @thm:crd-hessenberg gereğince, $\kappa \times \kappa$'dan $\kappa$'ya birebir örten bir fonksiyonu sabit tutalım. Bundan, uzunluk üzerinde özyinelemeyle, $\kappa$'dan $\kappa$ içindeki bütün sonlu dizilerin kümesine örten bir dönüşüm elde ederiz. Ayrıca @thm:zfc-ackermann gereğince, $\omega$'dan formüllerin kodlarına örten bir dönüşümü sabit tutarız. Bu seçimlerin sayısı sonludur. Bunlardan, $\kappa$'dan, bir kod ile değerleri $\kappa$'da olan bir $s$ atamasının oluşturduğu $(\varphi, s)$ ikililerinin kümesine örten bir $e$ dönüşümü elde ederiz.

*Tarif.* $f$, $\kappa$'dan bir $A$ kümesine örten bir dönüşüm olsun. $\kappa$ üzerinde $f^+$ dönüşümünü şöyle tanımlayın. $e(\xi) = (\varphi, s)$ olsun. $f \circ s$, belki $x_0$ dışında, $\varphi$'nin bütün serbest değişkenlerinde tanımlıysa $f^+(\xi) = D(A, \varphi, f \circ s)$ olsun. Değilse $f^+(\xi) = A$ olsun. Değerleri $A$'da olan her atama, en az bir $s$ için $f \circ s$'dir, çünkü yalnızca sonlu sayıda değeri vardır. Bu yüzden $f^+$, $\kappa$'dan $\operatorname{Def}(A)$'ya örten bir dönüşümdür.

*Özyineleme.* $1 \le \beta \le \alpha$ için $\kappa$'dan $L_\beta$'ya örten $f_\beta$ dönüşümlerini tanımlarız. Her $\xi$ için $f_1(\xi) = 0$ ve ayrıca $f_{\beta + 1} = (f_\beta)^+$ olsun. Bir limit $\lambda$ ve bir $(\xi, \eta)$ ikilisi için, ikilinin numarası $\zeta < \kappa$ olmak üzere, $1 \le g(\xi) < \lambda$ ise $f_\lambda(\zeta) = f_{g(\xi)}(\eta)$, değilse $f_\lambda(\zeta) = 0$ olsun. $g$, $\alpha$'ya örten olduğundan $g(\xi)$ değerleri her $\beta < \lambda$ ordinalini içerir, bu yüzden $f_\lambda$, $L_\lambda$'ya örtendir. Hiçbir adım bir seçim yapmaz, bu yüzden bu, @thm:tfr-recursion içindeki gibi bir özyinelemedir. Şimdi $f_\alpha$, $\kappa$'dan $L_\alpha$'ya örten bir dönüşümdür. $x \in L_\alpha$ elemanını $f_\alpha(\xi) = x$ olan en küçük $\xi$'ye gönderirsek $\kappa$'ya birebir bir fonksiyon elde ederiz. Bu yüzden $|L_\alpha| \le \kappa$ olur.
:::

@fig:cstr-sizes, $V_\alpha$ ile $L_\alpha$'nın büyüklüklerini karşılaştırır.

::: figure fig:cstr-sizes {fig=f9-cstr-sizes width=0.95}
$\omega$ yakınındaki aşamaların büyüklükleri. Üst satır $V_\alpha$, alt satır $L_\alpha$'dır. $\omega$'ya kadar eşittirler. Bundan sonra, $\alpha$'sı sayılabilir olan her $L_\alpha$ sayılabilirdir, $V_{\omega + 1}$'in ise şimdiden $2^{\aleph_0}$ elemanı vardır. $\beth_{\omega_1}$ sayısı (@def:crd-beth), $\aleph_0$'dan kuvvet kümesinin $\omega_1$ adımıyla elde edilir. Sayılabilir olmayan ilk $L_\alpha$ aşaması $L_{\omega_1}$'dir.
:::

Madde 4 bir sayıdan fazlasını gösterir. $x \in \mathbf{L}$ ise, en az bir sonsuz $\alpha$ için $x \subseteq L_\alpha$ olur ve bir ordinalden $L_\alpha$'ya birebir örten bir fonksiyon, $x$'in bir iyi sıralamasını verir. Demek ki ZF'de her inşa edilebilir küme iyi sıralanabilir. Bunu Kısım 2.5'te kullanırız.

::: example ex:cstr-stages (Bir küme ne zaman ortaya çıkar?)
Madde 2 gereğince $\omega + 3$ ordinali $L_{\omega + 4}$'tedir ve $L_{\omega + 3}$'te değildir.

Çift sayıların $E$ kümesi $L_\omega$'nın bir alt kümesidir ve sonsuzdur, bu yüzden $L_\omega$'da değildir. $L_{\omega + 1}$'dedir. Bunun için $V_\omega$ üzerinde bir formüle ihtiyacımız vardır ve $V_\omega$ toplamadan söz edebiliyorsa “$x = m + m$ olan bir $m$ doğal sayısı vardır” böyle bir formüldür. Söz edebilir: $x = m + m$, ancak ve ancak tanım kümesi $m + 1$ olan, $f(0) = m$, $i < m$ için $f(i + 1) = f(i) + 1$ ve $f(m) = x$ koşullarını sağlayan bir $f$ fonksiyonu varsa geçerlidir. Bu $f$, sayı ikililerinin sonlu bir kümesidir, bu yüzden $V_\omega$'dadır.

$\{\omega, 5\}$ kümesi $L_{\omega + 1}$'in sonlu bir alt kümesidir, bu yüzden $L_{\omega + 2}$'dedir. $L_\omega$'nın bir alt kümesi değildir, bu yüzden $L_{\omega + 1}$'de değildir.
:::

## Hangi sayı kümeleri önce gelir?

$\mathfrak{N} = (\omega, 0, S, +, \cdot, <)$ aritmetiğin standart modeli olsun (@def:pa-standard-model). $\omega$'nın bir alt kümesi $\mathfrak{N}$'de tanımlanabilirse ona *aritmetik* denir. Çift sayılar ve asal sayılar aritmetiktir. Temsil edilebilirlik teoremi (@prop:inc-representability) gereğince, bir programın karar verdiği her sayı kümesi de aritmetiktir.

::: proposition prop:cstr-arithmetical (İlk yeni gerçek sayılar)
1. Bir $X \subseteq \omega$ kümesi, ancak ve ancak aritmetik ise $L_{\omega + 1}$'dedir.
2. $\mathrm{Tr} \subseteq \omega$, aritmetiğin doğru cümlelerinin Gödel numaralarının kümesi olsun. O zaman $\mathrm{Tr} \in L_{\omega + 2}$ ve $\mathrm{Tr} \notin L_{\omega + 1}$ olur.
:::

Madde 2'nin ispatı bu kısmın en zor ispatıdır. İlk okumada onu atlayabilirsiniz. Bölümün geri kalanı yalnızca önermenin ifadesini kullanır.

::: proof
*Madde 1, aritmetikten kümelere.* $\omega$ kümesi $V_\omega$ üzerinde tanımlanabilir, çünkü $V_\omega$'daki ordinaller doğal sayılardır. Toplam, @ex:cstr-stages içindeki sonlu fonksiyonlarla tanımlanabilir. Çarpım için $f(0) = 0$ ve $f(i + 1) = f(i) + m$ alın. Böylece $\mathfrak{N}$ hakkındaki bir formülde her $k = m + n$, $k = m \cdot n$, $k = S(m)$ ve $m < n$ önermesinin yerine $(V_\omega, \in)$ hakkında bir formül koyabilir ve her niceleyiciyi $\omega$ ile sınırlayabiliriz. Yeni formül, $V_\omega$ üzerinde aynı sayı kümesini tanımlar.

*Madde 1, kümelerden aritmetiğe.* Ackermann'ın $\omega$'dan $V_\omega$'ya birebir örten $d$ fonksiyonunu kullanırız (@thm:zfc-ackermann). Burada $d(m) \in d(n)$, ancak ve ancak $n$'nin $m$ numaralı biti 1 ise geçerlidir. Buna bir program karar verir, bu yüzden bağıntı $\mathfrak{N}$'de bir $\varepsilon(m, n)$ formülüyle tanımlanabilir. $V_\omega$ hakkındaki bir $\varphi$ formülünde $u \in v$ yerine $\varepsilon(u, v)$ koyarız. Yeni $\varphi^*$ formülünün $\mathfrak{N}$'de $n$ için doğruluk değeri, $\varphi$'nin $V_\omega$'da $d(n)$ için doğruluk değeridir. Bir $p = d(k)$ parametresi, tanımlanabilir olan $k$ sayısına dönüşür. Şimdi $\varphi$, $V_\omega$ üzerinde bir $X \subseteq \omega$ kümesini tanımlasın. Küme olarak $n$ sayısının bir $c(n)$ kodu vardır; burada $c(0) = 0$ ve $c(n + 1) = c(n) + 2^{c(n)}$ olur. $c$'yi bir program hesaplar, bu yüzden grafiği $\mathfrak{N}$'de tanımlanabilir. O zaman $n \in X$, ancak ve ancak $\varphi^*$ formülü $c(n)$ için doğru ise geçerlidir ve bu, $\mathfrak{N}$ hakkında bir formüldür.

Aynısı bir $Y \subseteq V_\omega$ kümesi için de işler: bu küme, ancak ve ancak elemanlarının kodlarının kümesi aritmetik ise $L_{\omega + 1}$'dedir. Bunun için $x \in V_\omega$ elemanını koduna gönderen fonksiyona ihtiyacımız vardır. Bu fonksiyon $V_\omega$ üzerinde tanımlanabilir, çünkü $x$'in kodu $\{x\} \cup \operatorname{TC}(x)$ üzerindeki sonlu bir fonksiyonla bulunur.

*Madde 2.* Tarski'nin teoremi (@thm:inc-tarski) gereğince $\mathrm{Tr}$ aritmetik değildir, bu yüzden madde 1 gereğince $L_{\omega + 1}$'de değildir.

Onun bir aşama yukarıda olduğunu gösterelim. $S_n$, $\mathfrak{N} \models \psi[a]$ olan $(g, a)$ ikililerinin kümesi olsun. Burada $g$, en çok $n$ bağlaç ve niceleyici içeren bir $\psi$ formülünün Gödel numarasıdır ve $a$, formülün serbest değişkenlerine sayıların bir atamasıdır. Her $S_n$, $V_\omega$'nın bir alt kümesidir.

*Her $S_n$, $L_{\omega + 1}$'dedir.* $n$ üzerinde tümevarım kullanırız. $n = 0$ için formüller, terimler arasındaki denklemler ve eşitsizliklerdir ve doğruluk değerlerini bir program bulur. Bu yüzden $S_0$, $V_\omega$ üzerinde tanımlanabilir. Bir formül $S_n$'yi $V_\omega$ üzerinde tanımlıyorsa, $S_{n+1}$ için de bir formül elde ederiz. Örneğin, $\exists v_i\, \psi$ biçimindeki bir $g$ formülü için $(g, a) \in S_{n+1}$, bir $b$ sayısı $(g', a') \in S_n$ veriyorsa geçerlidir. Burada $g'$, $\psi$'nin Gödel numarasıdır ve $a'$, $v_i$'deki değeri $b$ olan $a$'nın $\psi$'nin serbest değişkenlerine kısıtlanmışıdır. Öbür durumlar benzerdir. $S_{n+1}$'in formülü $S_n$'nin formülünden daha uzundur, bu yüzden bu, bütün $n$'ler için $V_\omega$ üzerinde tek bir formül vermez.

*$L_{\omega + 1}$ üzerinde bir formül.* Doğruluk kuralları, bir formülün ikililerinin, formülün parçalarının ikililerine nasıl bağlı olduğunu söyler. Bir $S \subseteq V_\omega$ kümesi için, bu kurallar en çok $n$ bağlaç ve niceleyici içeren her formül için geçerliyse ve $S$ yalnızca böyle formüllerin ikililerini içeriyorsa, $S$, $n$'ye kadar *kurallara uyar* deriz. İşaretlerin sayısı üzerinde tümevarımla, $n$'ye kadar kurallara uyan biricik küme $S_n$'dir. Bu koşuldaki bütün niceleyiciler $V_\omega$ üzerinde değişir. Koşulda sözü geçen Gödel numaraları arasındaki bağıntılara ve $S_0$ kümesine programlar karar verir, bu yüzden bunlar $L_{\omega + 1}$'in elemanlarıdır. Bunları ve $V_\omega$'yı parametre olarak alırız. O zaman şu geçerlidir:
$$ t \in \mathrm{Tr} \iff \text{şunlar vardır: } n \in \omega \text{ ve } S \text{ öyle ki } S \text{ şu sayıya kadar kurallara uyar: } n \text{ ve } (t, \emptyset) \in S . $$
İspatladığımız gibi, $L_{\omega + 1}$ üzerinde $S$ değişkeni her $S_n$'yi bulur. Bu yüzden bu formül $\mathrm{Tr}$'yi $L_{\omega + 1}$ üzerinde tanımlar ve $\mathrm{Tr} \in L_{\omega + 2}$ olur.
:::

@fig:cstr-arithmetic bu sayı kümelerinin nerede ortaya çıktığını gösterir.

::: figure fig:cstr-arithmetic {fig=f9-cstr-arithmetic width=0.95}
İlk aşamalardaki doğal sayı kümeleri. Sonlu kümeler $L_\omega$'da, aritmetik kümeler $L_{\omega + 1}$'dedir ve doğru cümlelerin $\mathrm{Tr}$ kümesi $L_{\omega + 2}$'de ortaya çıkar. Sonra yeni kümeler ortaya çıkmaya devam eder.
:::

$\omega + 1$'de bir formülün niceleyicileri sonlu nesneler üzerinde değişir. $\omega + 2$'de sonlu nesnelerin kümeleri üzerinde de değişirler ve bu kümelerden biri, verilen bir uzunluğa kadar doğruluk hakkındaki bütün bilgiyi tutabilir. Her yeni aşamanın eklediği şey budur: önceki aşamaya tamamlanmış bir nesne olarak bakabilir.

::: check chk:cstr-levels
1. $\{\omega + 1\}$ hangi aşamada ortaya çıkar ve $(\omega, \omega) = \{\{\omega\}\}$ hangi aşamada ortaya çıkar?
2. $L_{\omega + 1}$ neden sayılabilirdir ve neden asal sayıların sonsuz bir kümesi olan bir elemanı vardır?
3. $L_{\omega + 1} = \operatorname{Def}(V_\omega)$, elemanlarının keyfî birleşimleri altında kapalı mıdır?
4. @prop:cstr-levels içindeki madde 4'ün ispatı sonlu sayıda nesneyi nerede sabitler ve bu neden seçim aksiyomunun bir kullanımı değildir?
:::
