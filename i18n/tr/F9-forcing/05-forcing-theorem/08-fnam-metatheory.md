---
title: Bir zorlama argümanı neyi ispatlar
source: content/F9-forcing/05-forcing-theorem/08-fnam-metatheory.md
source_hash: "a5c38545"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M[G]$'nin her zaman $\aleph_2$ gerçek sayıdan oluşan bir küme içermesini sağlayan bir kısmi sıralı küme bulduğunuzu varsayın. İspatınız “$M$, ZFC'nin sayılabilir geçişken bir modeli olsun” diye başlıyor. Ama ZFC tutarlıysa, ZFC böyle bir modelin var olduğunu ispatlamaz (@prop:absm-no-model). Neyi ispatlamış oldunuz?

## Modellerden tutarlılığa

Olası bir çelişkiye bakın. ZFC, CH'nin değillemesiyle birlikte tutarsızsa, $\bot$ için bir ispat vardır. Bu ispat sonlu bir metindir ve yalnızca sonlu sayıda aksiyom kullanır, diyelim ki 20 tane. Demek ki bu 20 aksiyomun ve $\neg$CH'nin doğru olduğu bir $M[G]$ genişlemesine ihtiyacımız var. @thm:fnam-zfc teoreminin 2. maddesi, $M$ için yeterli olan sonlu bir $\Lambda$ listesi verir ve sonlu bir liste için bir model vardır.

::: theorem thm:fnam-consistency (Zorlama ve tutarlılık)
$\psi$, kümeler teorisinin bir cümlesi olsun. ZFC'nin aksiyomlarından oluşan öyle bir sonlu $\Lambda_0$ listesi olduğunu varsayalım ki ZFC şunu ispatlasın:

> $\Lambda_0$'ın her sayılabilir geçişken $M$ modeli için öyle bir $\mathbb{P} \in M$ zorlama kısmi sıralı kümesi ve $\mathbb{P}$ üzerinde $M$'ye göre jenerik öyle bir $G$ filtresi vardır ki $\psi$, $M[G]$'de doğrudur.

ZFC tutarlıysa, $\psi$ aksiyomu eklenmiş ZFC de tutarlıdır.

ZFC “$\mathbb{1} \Vdash^* \psi$ olacak şekilde bir $\mathbb{P}$ zorlama kısmi sıralı kümesi vardır” cümlesini ispatlıyorsa varsayım doğrudur.
:::

::: proof
ZFC ve $\psi$'den bir çelişkinin ispatı olduğunu varsayalım. $\Delta$, bu ispattaki ZFC aksiyomlarının sonlu listesi olsun. @thm:fnam-zfc teoreminin 2. maddesi, $\Delta$ için sonlu bir $\Lambda_1$ listesi verir. $\Lambda$, $\Lambda_0$ ile $\Lambda_1$'in birlikte oluşturduğu liste olsun.

Şimdi ZFC içinde akıl yürütelim. @thm:absm-ctm gereğince $\Lambda$'nın sayılabilir geçişken bir $M$ modeli vardır. Varsayım gereğince öyle $\mathbb{P}$ ve $G$ vardır ki $\psi$, $M[G]$'de doğrudur. $\Lambda_1$'in seçimi gereğince $\Delta$'nın bütün cümleleri $M[G]$'de doğrudur. Böylece $\Delta$'nın ve $\psi$'nin doğru olduğu, boş olmayan bir küme elde ederiz. Mantık kuralları, bir kümede doğru olan cümlelerden o kümede doğru olan cümlelere götürür. Verilen ispatı adım adım izleriz ve $\bot$, $M[G]$'de doğru olur. Bu saçmadır. Demek ki ZFC bir çelişki ispatlar.

Son iddia için $\Lambda_0$, cümleyi ispatlayan aksiyomları ve zorlama teoreminin $\psi$ için ispatının $M$'de kullandığı aksiyomları içersin. $M$, $\Lambda_0$'ın sayılabilir geçişken bir modeliyse, öyle bir $\mathbb{P} \in M$ vardır ki $\mathbb{1} \Vdash^* \psi$, $M$'de doğrudur. Jenerik bir $G$ filtresi alalım. @lem:fnam-star-truth gereğince $\psi$, $M[G]$'de doğrudur.
:::

İspat ne kullanır? Bir teorideki bir çelişki ispatını, öbür teorideki bir çelişki ispatına dönüştürür. Her adım, sonlu metinler üzerinde sonlu bir işlemdir. Bu yüzden teorem, sonlu ispatlar üzerine bir önermedir ve sonlu nesnelerin zayıf bir teorisi onu ispatlayabilir. ZFC'nin bir modeline ihtiyaç duymaz. Bu bölümdeki “ZFC'nin sayılabilir geçişken modeli” sözleri, Kısım 1.7'nin söylediği gibi, kısa bir konuşma biçimidir.

Temel teori ZFC'den büyük olabilir. $\chi$ bir cümle olsun, örneğin büyük bir kardinal hakkında bir cümle. $\chi$ eklenmiş ZFC, varsayımı, $\chi$ eklenmiş ZFC'nin aksiyomlarından oluşan sonlu bir listenin modelleri için ispatlıyorsa, $\chi$ eklenmiş ZFC'nin tutarlılığı $\psi$ eklenmiş ZFC'nin tutarlılığını verir. İspat aynıdır.

## Hangi önermeler aynı kalır

$M$ ve $M[G]$ geçişkendir ve $M \subseteq M[G]$ olur. Bu yüzden Bölüm 1 bize neyin değişemeyeceğini söyler. Tabloda $x$ ve $\alpha$, $M$'dedir.

| önerme | $M$'den $M[G]$'ye | $M[G]$'den $M$'ye |
|---|---|---|
| $x$ üzerine $\Delta_0$ önermesi | evet | evet |
| $\alpha$ bir ordinaldir, $\alpha = \omega$ | evet | evet |
| $x$ sayılabilirdir | evet | hayır |
| $\alpha$ bir kardinaldir | hayır | evet |
| CH | hayır | hayır |

*Sayılabilir.* $x$ ile $\omega$ arasında $M$'de bulunan birebir örten bir fonksiyon, $M[G]$'de de yerindedir. Ama $M[G]$'de yeni bir tane olabilir. $\mathbb{P} = \operatorname{Fn}(\omega, \omega_1^M)$ olsun. @prop:fpos-generic-function gereğince jenerik filtre, $\omega$'dan $\omega_1^M$ üzerine örten bir fonksiyon verir. Demek ki $M$'nin $\omega_1$ dediği ordinal $M[G]$'de sayılabilirdir ve orada artık bir kardinal değildir.

*Kardinaller.* $M$'deki bir fonksiyon $\alpha$'nın bir kardinal olmadığını gösteriyorsa, aynı fonksiyon $M[G]$'dedir. Demek ki $M[G]$'de, $M$'nin kardinallerinden başka kardinal yoktur.

*CH.* Her iki “hayır” cevabı da Bölüm 6'dan gelir. Kısım 6.4, CH'yi bir genişlemede yanlış yapar, Kısım 6.6 ise doğru yapar.

::: pitfall
“$M[G]$'nin ordinalleri $M$'ninkilerle aynıdır” cümlesi, kardinallerinin de aynı olduğunu söylemez. Bir zorlama argümanında $\aleph_1$ ve $2^{\aleph_0}$ bir modelin içinde okunmalıdır. Bir kuşku varsa $\omega_1^M$ ya da $\omega_1^{M[G]}$ yazın.
:::

## Boole değerleri

Zorlama dilinin bir $\varphi$ önermesi, bazı koşullar tarafından zorlanıp başka koşullar tarafından zorlanmayabilir. Onu zorlayan koşulların hepsi birlikte tek bir nesnedir.

::: definition def:fnam-boolean-value (Boole değeri)
$\mathbb{B} = \operatorname{RO}(\mathbb{P})$, $M$'de hesaplanmış olsun. Zorlama dilinin, adları $M^{\mathbb{P}}$'de olan bir $\varphi$ önermesinin **Boole değeri** (Boolean value) şudur:
$$ \lVert \varphi \rVert = \{p \in \mathbb{P} : p \Vdash \varphi\} . $$
:::

@cor:fnam-rules gereğince $U = \lVert \varphi \rVert$ kümesi açıktır ve $U$, $p$'nin altında yoğunsa $p \in U$ olur. Demek ki $U = \neg \neg U$ olur ve $\lVert \varphi \rVert$ düzenli açık bir kümedir, yani $\mathbb{B}$'nin bir elemanıdır. @thm:fpos-completion teoreminden, tamlamaya giden $e: \mathbb{P} \to \mathbb{B}$ dönüşümünü hatırlayın. Burada $\neg U = \{q : q \perp u \text{ her } u \in U \text{ için}\}$ olur.

::: proposition prop:fnam-boolean-rules (Boole değerleri için kurallar)
$\varphi$ ve $\psi$, zorlama dilinin önermeleri olsun.

1. $e(p) \le \lVert \varphi \rVert$ eşitsizliği ancak ve ancak $p \Vdash \varphi$ ise doğrudur.
2. $\lVert \neg \varphi \rVert = \neg \lVert \varphi \rVert$, $\lVert \varphi \wedge \psi \rVert = \lVert \varphi \rVert \wedge \lVert \psi \rVert$ ve $\lVert \varphi \vee \psi \rVert = \lVert \varphi \rVert \vee \lVert \psi \rVert$ olur.
3. $\lVert \forall x\, \varphi(x) \rVert = \bigwedge_\tau \lVert \varphi(\tau) \rVert$ ve $\lVert \exists x\, \varphi(x) \rVert = \bigvee_\tau \lVert \varphi(\tau) \rVert$ olur. Burada $\tau$, $M^{\mathbb{P}}$'yi tarar.
4. $G$, $\mathbb{P}$ üzerinde $M$'ye göre jenerikse, $\varphi$ önermesi ancak ve ancak $G \cap \lVert \varphi \rVert \ne \emptyset$ ise $M[G]$'de doğrudur.
:::

::: proof
*Madde 1.* $\lVert \varphi \rVert$ kümesi düzenli açıktır. Bu yüzden $e(p) = \neg \neg \mathord{\downarrow} p$ kümesini ancak ve ancak $\mathord{\downarrow} p$ kümesini içeriyorsa içerir. Bu da $p \Vdash \varphi$ demektir.

*Madde 2 ve 3.* @cor:fnam-rules gereğince $p \Vdash \neg \varphi$ bağıntısı ancak ve ancak hiçbir $q \le p$, $\lVert \varphi \rVert$ içinde değilse doğrudur. $\lVert \varphi \rVert$ açık olduğundan bu, $p$'nin onun bütün elemanlarıyla bağdaşmadığını söyler. $\mathbb{B}$'de en büyük alt sınırlar kesişimlerdir, bu yüzden $\wedge$ ve $\forall$ için kurallar @lem:fnam-forces-rules içindeki kurallardır. Düzenli açık kümelerden oluşan bir ailenin en küçük üst sınırı, birleşimin $\neg \neg$'sidir, yani birleşimin $p$'nin altında yoğun olduğu $p$'lerin kümesidir. Bu, $\vee$ ve $\exists$ için kuraldır. $\lVert \varphi(\tau) \rVert$ kümeleri $M$'de bir küme oluşturur, çünkü $\mathbb{B}$'nin elemanlarıdır.

*Madde 4.* Bu, @thm:fnam-truth teoremidir.
:::

$\mathbb{P} = \{\mathbb{1}, a, b\}$ için $\mathbb{B}$ cebirinin dört elemanı $\emptyset$, $\{a\}$, $\{b\}$ ve $\mathbb{P}$'dir. $\tau = \{(\emptyset, a)\}$ adı için $\lVert \tau = \check{0} \rVert = \{b\}$ ve $\lVert \tau = \check{1} \rVert = \{a\}$ olur. Bu ikisinin en küçük üst sınırı $\mathbb{P}$'dir. Oysa $a$ ve $b$ dışında hiçbir koşul, iki eşitlikten hangisinin geçerli olduğuna karar vermez.

Demek ki “$\varphi$, $p$ tarafından zorlanır” bir cebirdeki bir eşitsizliktir ve her önermenin $\mathbb{B}$'de bir doğruluk değeri vardır. $0$ ile $1$ arasındaki değerler, $\mathbb{1}$'in karar vermediği önermelere aittir.

## Evren üzerinde zorlama

Kitaplar sık sık “$G$, $\mathbf{V}$'ye göre jenerik olsun” diye yazar. $\mathbb{P}$'nin her koşulunun bağdaşmayan iki genişlemesi varsa, böyle bir filtre yoktur: $\mathbb{P} \setminus G$ kümesi yoğundur (@prop:fpos-not-in-model önermesinin ispatı). Ama $\Vdash^*$ bağıntısı ve Boole değerleri $\mathbf{V}$'de anlamlıdır. Bunlar yalnızca adlardan ve koşullardan söz eder.

::: proposition prop:fnam-universe (Evren üzerinde zorlama)
ZFC'nin her $\sigma$ aksiyomu için ZFC şunu ispatlar: her $\mathbb{P}$ zorlama kısmi sıralı kümesi için $\mathbb{1} \Vdash^* \sigma$ olur. $\mathbb{1} \Vdash^* \varphi$ ise ve $\psi$, $\varphi$'den mantık yoluyla çıkıyorsa, $\mathbb{1} \Vdash^* \psi$ olur.
:::

::: proof
$\mathbb{1} \Vdash^* \sigma$ ifadesinin bir kısmi sıralı küme için yanlış olduğunu varsayalım. @lem:fnam-star-rules lemmasının 3. maddesi gereğince $p \Vdash^* \neg \sigma$ olan bir $p$ koşulu vardır. Demek ki “$p \Vdash^* \neg \sigma$ olacak şekilde $\mathbb{P}$ ve $p \in \mathbb{P}$ vardır” cümlesi doğrudur. @cor:absm-ctm-parameters gereğince bu cümle, istediğimiz kadar uzun sonlu bir listenin sayılabilir geçişken bir $M$ modelinde doğrudur. Böyle $\mathbb{P}, p \in M$ ve $p \in G$ olan jenerik bir $G$ filtresi alalım. O zaman $\sigma$, $M[G]$'de yanlıştır ve bu, @thm:fnam-zfc teoreminin 2. maddesiyle çelişir. İkinci iddianın ispatı aynıdır: aksi hâlde bir $M[G]$ modeli $\varphi$'yi ve $\neg \psi$'yi sağlardı.
:::

Demek ki “$G$, $\mathbf{V}$'ye göre jenerik olsun ve $\mathbf{V}[G]$'de çalışalım” sözü, $\Vdash^*$ hakkında bir ispat olarak okunabilir. İspatın her cümlesi, $\mathbb{1}$ tarafından ya da metnin $G$'de bulundurduğu koşul tarafından zorlanır. Kısım 12.4, bu okumaya ait olan, Boole değerli adlar modelini kurar. Bu ciltte sayılabilir modellerle devam ederiz, çünkü orada filtre, elinizde tutabileceğiniz bir kümedir.

::: check chk:fnam-metatheory
1. Bir öğrenci şöyle diyor: “Zorlama, ZFC'nin CH'yi ispatlamadığını gösterir, ama yalnızca ZFC'nin sayılabilir geçişken bir modelinin var olduğu varsayımı altında.” Ne cevap verirsiniz?
2. “$x$ sonludur” önermesi $M$'de ve $M[G]$'de aynı mıdır? Peki “$x$, $\omega$'nın bütün alt kümelerinin kümesidir” önermesi?
3. $\operatorname{Fn}(\omega, 2)$ için $\lVert \check{0} \in \dot{c} \rVert$ kümesini ve $\mathbb{B}$'deki tümleyenini betimleyin.
4. $\mathbb{1}$'in ne $\varphi$'yi ne de $\neg \varphi$'yi zorladığını varsayın. $\lVert \varphi \rVert$ hakkında ne biliyorsunuz?
:::
