---
title: Ters fonksiyon ve kapalı fonksiyon teoremleri
source: content/N2-multivariable-calculus/08-inverse-implicit/index.md
source_hash: "2289d38a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ uzayını kendisine götüren bir doğrusal dönüşümün, ancak ve ancak determinantı sıfırdan farklı ise tersi vardır. Türevlenebilir bir dönüşüm küçük ölçekte doğrusal bir dönüşüme benzer: $\mathbf{a}$ noktasının yakınında $\mathbf{f}$ dönüşümü, $\mathbf{f}(\mathbf{a}) + D\mathbf{f}(\mathbf{a})(\mathbf{x} - \mathbf{a})$ afin dönüşümüne yakındır. Bu yüzden $D\mathbf{f}(\mathbf{a})$ matrisi tersinir olduğunda $\mathbf{f}$ dönüşümünün $\mathbf{a}$ yakınında bir tersi olmasını bekleriz. @fig:inv-ift-grid içindeki resim bunu bir karmaşık sayının karesini alan dönüşüm için gösterir: $\mathbf{a}$ yakınındaki küçük bir ızgara, eğri bir ızgaraya gider. Bu eğri ızgara, aynı ızgaranın doğrusal yaklaşım altındaki görüntüsüne yakındır.

::: figure fig:inv-ift-grid {fig=n2-ift-grid width=0.95}
$\mathbf{a} = (1, 0.5)$ yakınında $\mathbf{f}(x, y) = (x^2 - y^2, 2xy)$ dönüşümü. (a) $\mathbf{a}$ çevresinde kare bir ızgara. (b) Izgaranın $\mathbf{f}$ altındaki görüntüsü, yani $\mathbf{f}(\mathbf{a}) = (0.75, 1)$ çevresinde eğri bir ızgara. Üzerinde, aynı ızgaranın $\mathbf{f}(\mathbf{a}) + D\mathbf{f}(\mathbf{a})(\mathbf{x} - \mathbf{a})$ afin yaklaşımı altındaki görüntüsü kesikli çizgiyle gösterilmiştir. $\mathbf{f}(\mathbf{a})$ yakınında iki ızgara neredeyse çakışır.
:::

Ters fonksiyon teoremi bu beklentiyi kesin hâle getirir. İspatı denklem çözmek için bir araca ihtiyaç duyar ve biz N1'deki büzülme ilkesini alıp $\mathbb{R}^n$ uzayına taşırız. İspat bir yöntem de verir: $\mathbf{f}(\mathbf{x}) = \mathbf{y}$ denkleminin çözümünü bir dizinin limiti olarak bulur.

Kapalı fonksiyon teoremi ilgili bir soruyu yanıtlar. $F(x, y) = 0$ denklemi ne zaman $y$'yi $x$'in bir fonksiyonu olarak tanımlar? $x^2 + y^2 = 1$ çemberi $(0.6, 0.8)$ yakınında $\sqrt{1 - x^2}$ fonksiyonunun grafiğidir, ama $(1, 0)$ yakınında $x$'in hiçbir fonksiyonunun grafiği değildir. Teorem, $F_y$ kısmi türevinin belirleyici olduğunu söyler: sıfırdan farklı olduğu yerde denklem $y$'yi $x$'in türevlenebilir bir fonksiyonu olarak tanımlar. Birçok değişkende, Jacobi matrisinin uygun $m \times m$ bloğu tersinir olduğunda, $n$ bilinmeyenli $m$ denklem bilinmeyenlerden $m$ tanesini geri kalanların fonksiyonları olarak tanımlar. O zaman bir düzey kümesi, her noktasının yakınında bir fonksiyonun grafiğidir ve teğet uzayı bir matrisin çekirdeğidir.

Son kısım, yerel doğrusallık fikrini bir algoritmaya çevirir. Newton yöntemi, $n$ bilinmeyenli $n$ denklemden oluşan bir sistemi bir doğrusal sistemler dizisiyle çözer ve bir çözümün yakınında doğru basamak sayısı her adımda iki katına çıkar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dönüşümün bir nokta yakınında tersinir olup olmadığına Jacobi determinantıyla karar vermek ve yerel tersin türevini hesaplamak;
- bir dönüşümün tanım kümesinin her noktası yakınında tersinir olduğu hâlde neden bire bir olmayabileceğini açıklamak;
- denklemleri çözmek ve bir yaklaşımın hatasını sınırlamak için $\mathbb{R}^n$ uzayında büzülme ilkesini kullanmak;
- ters fonksiyon teoremini büzülmeyle ispatlamak ve kapalı fonksiyon teoremini ondan türetmek;
- bir denklemin ya da bir sistemin hangi değişkenleri geri kalanların fonksiyonları olarak tanımladığına karar vermek ve bu kapalı fonksiyonların türevlerini hesaplamak;
- regüler değerleri tanımak ve bir düzey kümesinin teğet uzayını bir Jacobi matrisinin çekirdeği olarak betimlemek;
- doğrusal olmayan denklem sistemlerini Newton yöntemiyle çözmek ve bu yöntemin karesel yakınsamasını açıklamak.

## Ön koşullar

Bölüm 1'den operatör normunu bilmeniz gerekir (@def:operator-norm, @prop:rn-operator-norm-rules). Bölüm 2'den açık ve kapalı kümeleri ve $\mathbb{R}^n$ uzayının tamlığını bilmeniz gerekir (@def:open-set, @def:closed-set, @prop:top-cauchy-complete, @prop:top-closed-sequences). Bölüm 4 ve 5'ten tam türevi, Jacobi matrisini, $C^1$ sınıfını, zincir kuralını ve ortalama değer eşitsizliğini bilmeniz gerekir (@def:total-derivative, @def:jacobian-matrix, @def:class-c1-rn, @thm:chain-rule-rn, @thm:mean-value-inequality). N1'den büzülme dönüşümü teoremini ve tek değişkenli Newton yöntemini bilmeniz gerekir (@thm:contraction-fixed-point, @alg:newton). A1'den tersinir matrisleri, çekirdeği ve LU ayrışımını bilmeniz gerekir (@thm:invertible-matrix, @def:kernel, @alg:lu).
