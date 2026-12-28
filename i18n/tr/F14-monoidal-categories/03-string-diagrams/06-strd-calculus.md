---
title: Resimler arasında eşitlikler
source: content/F14-monoidal-categories/03-string-diagrams/06-strd-calculus.md
source_hash: "9849fa7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $M$ monoid nesnesinin bir $m \colon M \otimes M \to M$ çarpımı ve bir $i \colon I \to M$ birimi vardır (@def:mcc-monoid-object). Resimlerde $m$, iki ipin birleştiği bir nokta, $i$ ise bir ipin başladığı bir noktadır. Birleşme yasası, üç yapraklı iki ağacın eşit olduğunu söyler. Hamle, önce hangi iplerin birleştiğini değiştiremez, bu yüzden bu yasayı bir kural olarak ekleriz. Hamleyle ve böyle kurallarla birlikte nasıl hesap yaparız?

## Kurallı diyagramlar

$R$, $\Sigma$ üzerindeki paralel diyagramlardan oluşan $(d_i, e_i)$ ikililerinin bir kümesi olsun. $d$'den $d'$'ye @cor:strd-sound içindeki gibi sonlu sayıda adımla varıyorsak $d \sim_R d'$ yazarız.

::: proposition prop:strd-presentation (Kutular ve eşitlikler)
$\Sigma$ bir monoidal imza ve $R$, paralel diyagramlardan oluşan ikililerin bir kümesi olsun.

1. $S$ üzerindeki sözcükler ve diyagramların $\sim_R$ altındaki sınıfları, $\mathcal{D}(\Sigma)$'nın işlemleriyle bir $\mathcal{D}(\Sigma \mid R)$ katı monoidal kategorisi oluşturur.
2. $\mathcal{C}$ katı bir monoidal kategori ve $X$, $\Sigma$'nın, $R$'deki her ikili için $d_i(X) = e_i(X)$ olan bir ataması olsun. O zaman her $a$ harfini $X_a$'ya ve her $f$ kutusunu $X_f$'ye gönderen tam olarak bir $\mathcal{D}(\Sigma \mid R) \to \mathcal{C}$ katı monoidal funktörü vardır. Her $\mathcal{D}(\Sigma \mid R) \to \mathcal{C}$ katı monoidal funktörü bu yolla ortaya çıkar.
:::

::: proof
$d \sim_R d'$ olsun. O zaman uyan $e$ ve $h$ diyagramları için $e \circ d \sim_R e \circ d'$ ve $d \circ h \sim_R d' \circ h$ olur, çünkü adımlar yukarıda ve aşağıda herhangi katmanlara izin verir. Ayrıca $x \cdot d \cdot y \sim_R x \cdot d' \cdot y$ olur: $x' \cdot d_i \cdot y'$ üzerindeki bir yerine koyma, $x \, x' \cdot d_i \cdot y' \, y$ üzerindeki bir yerine koyma olur; bir hamle durumu ise @thm:strd-free ispatındadır. Demek ki $\circ$ ve $\otimes$, $\sim_R$ altındaki sınıflar üzerinde tanımlıdır. Aksiyomlar $\mathcal{D}(\Sigma)$'da geçerlidir ve $\sim_R$ bağıntısı $\sim$ bağıntısını içerir, dolayısıyla daha büyük sınıflar için de geçerlidirler. Bu, madde 1'i ispatlar.

Madde 2 için $D \colon \mathcal{D}(\Sigma) \to \mathcal{C}$, @thm:strd-free teoreminin $X$ için verdiği funktör olsun. @cor:strd-sound gereğince, $d \sim_R d'$ ise $D$'nin $d$ ve $d'$ üzerindeki değerleri eşittir. Dolayısıyla $\mathcal{D}(\Sigma \mid R)$ üzerinde bir funktör tanımlar ve $D$ katı monoidal olduğundan bu funktör de katı monoidaldir. $Q \colon \mathcal{D}(\Sigma) \to \mathcal{D}(\Sigma \mid R)$, bir diyagramı sınıfına gönderen katı funktör olsun. İddiadaki gibi iki funktör, @thm:strd-free gereğince, $Q$ ile bileşke alındıktan sonra aynıdır. $Q$ morfizmalar üzerinde örten olduğundan bu funktörler eşittir. Tersine, $E \colon \mathcal{D}(\Sigma \mid R) \to \mathcal{C}$ katı monoidal olsun. O zaman $E \circ Q$, $X_a = E(a)$, $X_f = E(f)$ atamasından gelir ve $d_i(X) = E(Q(d_i)) = E(Q(e_i)) = e_i(X)$ olur.
:::

::: example ex:strd-monoid (Bir monoidin kuralları)
$\Sigma$, $m \colon a \, a \to a$ ve $i \colon () \to a$ ile bir monoidin imzası olsun. $R$ şu üç eşitlikten oluşsun:
$$ m \circ (m \otimes 1) = m \circ (1 \otimes m) , \qquad m \circ (i \otimes 1) = 1_a , \qquad m \circ (1 \otimes i) = 1_a . $$
@prop:strd-presentation gereğince $\mathcal{D}(\Sigma \mid R)$'den katı bir $\mathcal{C}$ monoidal kategorisine giden bir katı monoidal funktör, $\mathcal{C}$'nin bir monoid nesnesiyle aynı şeydir. Demek ki bu resimlerle bir kez ispatladığımız bir eşitlik bütün monoid nesneleri için geçerlidir.
:::

## Skalerler

Bölüm 1, $\operatorname{End}(I)$ içinde $s \circ t = t \circ s$ olduğunu ispatlamak için Eckmann-Hilton argümanını kullandı (@cor:mnct-scalars). @fig:strd-scalars içinde iki kutu birbirinin çevresinde dolaşıyor.

::: figure fig:strd-scalars {fig=f14-strd-scalars width=0.95}
İki skaler değişmelidir. $s$ kutusu $t$'nin sol yanından aşağı iner. İlk resim $t \circ s$, son resim $s \circ t$'dir. Arada $s$ ve $t$ yan yana durur: önce $s$ daha yukarıdadır, sonra ikisi aynı yüksekliktedir, sonra $t$ daha yukarıdadır.
:::

Bütün sözcükler boştur, dolayısıyla yalnızca iki katman listesi vardır. Aralarındaki fark, $u = v = w = ()$ olan bir hamledir.

::: pitfall pit:strd-scalar (Bir skaler bir ipin içinden geçmez)
Bir $a$ ipinin solundaki bir $s$ skaleri $((), s, a)$ katmanıdır, sağındaki ise $(a, s, ())$ katmanıdır. Hiçbir hamle dizisi birinden öbürüne götürmez, çünkü bir katmanlı bir diyagramın hamlesi yoktur. @prop:mnct-two-actions gereğince iki değerin farklı olduğu bir monoidal kategori vardır: $\overline{\mathbb{C}}$'nin solundaki $i$ sayısı $i$ ile çarpmayı, sağındaki ise $-i$ ile çarpmayı verir. $\mathsf{Vect}_K$ içinde iki değer eşittir, ama bu, $R$'de fazladan bir kuraldır.
:::

## Çarpımlar ve yansımalar

$(g \otimes k) \circ (f \otimes h) = (g \circ f) \otimes (k \circ h)$ kuralı nasıl görünür? Sol yan resmi satır satır, $f, h, g, k$ olarak okur; sağ yan ise sütun sütun, $f, g, h, k$ olarak okur. Bu listeler arasındaki fark, $h$ ile $g$'nin yer değiştirdiği bir hamledir ve resim aynıdır.

Bir resim düşey bir doğruya ve yatay bir doğruya göre de yansıtılabilir. Ayna görüntüsü için bütün sözcükleri ters çevirir ve her katmanda sol ile sağın yerlerini değiştiririz. Baş aşağı resim için her kutunun kaynağı ile hedefinin yerlerini değiştirir ve katmanların sırasını ters çeviririz. Her iki yansıma da @eq:strd-move içindeki iki ikiliyi aynı türden iki ikiliye gönderir. Demek ki $d \sim_R d'$ ise yansıtılmış diyagramlar arasında yansıtılmış kurallarla aynı bağıntı vardır ve bir ispat dört ispat verir: resim, ayna görüntüsü, baş aşağı resim ve yarım dönüşle döndürülmüş resim.

Bir monoidin kurallarının ayna görüntüsü aynı kurallar kümesidir. Baş aşağı çevrildiklerinde bir $a \to a \, a$ kutusu ve bir $a \to ()$ kutusu için kurallar olurlar. Bunlar Bölüm 4'teki komonoid nesneleridir.

::: check chk:strd-calculus
1. @ex:strd-monoid örneğindeki üç kuralı resim olarak çizin. Birim kurallarının sağ yanı hangi resimdir?
2. Bir $z \colon a \to a$ kutusu $z \circ z = z$ eşitliğini sağlıyor. Bu kural altında $(z \otimes z) \circ (z \otimes 1)$'i sadeleştirin.
3. “$a$'nın solunda bir skaler” için dört resmin hangilerinde skaler $a$'nın sağındadır?
:::
