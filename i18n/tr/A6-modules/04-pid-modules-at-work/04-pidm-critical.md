---
title: Bir çizgenin kritik grubu
source: content/A6-modules/04-pid-modules-at-work/04-pidm-critical.md
source_hash: "254071fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Çizge üzerinde çipler

$G$, köşeleri $1, \dots, n$ olan, ilmeği bulunmayan bağlantılı bir çizge olsun ve $L$, onun [[graph-laplacian|Laplace matrisi]] (@def:graph-laplacian) olsun: $L = D - A$, köşegende dereceler ve her ayrıt için $-1$ bulunur. Her köşeye birkaç çip koyun. $c \in \mathbb{Z}^n$ vektörü sayıları kaydeder ve ona bir konfigürasyon deriz.

::: definition def:pidm-chip-firing (Çip ateşleme)
$G$'nin bir $v$ köşesini **ateşlemek** (fire), $v$ köşesinden ona bağlı her ayrıt boyunca bir çip göndermektir: $v$ köşesi $\deg v$ çip kaybeder ve $v$'nin her komşusu bir çip kazanır. Konfigürasyonlar üzerinde $v$'yi ateşlemek $c \mapsto c - Le_v$ dönüşümüdür. Tekrarlanan ateşleme sürecine **çip ateşleme** (chip firing) denir.
:::

::: lean def:pidm-chip-firing
:::

$v$ köşesi, herhangi bir sırayla, $f_v$ kez ateşlenirse sonuç $f = (f_1, \dots, f_n)$ için $c - Lf$ olur, çünkü hamleler toplanır. $L$'nin sütunlarının toplamı $0$ olduğundan çiplerin toplam sayısı korunur. @fig:pidm-chip-firing içindeki resim, $C_5$ döngü çizgesinde beş ateşleme gösterir.

::: figure fig:pidm-chip-firing {fig=a6-pidm-chip-firing width=0.95}
$0, \dots, 4$ köşeli $C_5$ döngü çizgesinde, $0$ köşesindeki dört çipten başlayan çip ateşleme. Her adımda ateşlenen köşe işaretlenmiştir: sırayla $0$, $0$, $1$, $4$, $0$ köşeleri ateşlenir ve konfigürasyonlar $(4, 0, 0, 0, 0)$, $(2, 1, 0, 0, 1)$, $(0, 2, 0, 0, 2)$, $(1, 0, 1, 0, 2)$, $(2, 0, 1, 1, 0)$ ve $(0, 1, 1, 1, 1)$'dir. Sonuncusu $f = (3, 1, 0, 0, 1)$ için $c - Lf$'dir ve hiçbir köşenin ateşlenmeye yetecek kadar çipi yoktur.
:::

Demek ki ateşlemenin $c$'den ulaşabildiği bütün konfigürasyonlar $c + L\mathbb{Z}^n$ yan kümesinde yer alır. Negatif sayıda çipe izin verirsek ateşleme negatif $f$ ile geriye de gidebilir. “Hangi konfigürasyonlar denktir?” sorusu o zaman $\mathbb{Z}^n / L\mathbb{Z}^n$ modülü hakkında bir soruya dönüşür.

## Kritik grup

Bir $q$ köşesi seçin ve $L_q$, $L$ matrisinden $q$'nun satırı ile sütunu silinerek elde edilen matris, yani indirgenmiş Laplace matrisi olsun.

::: definition def:pidm-critical-group (Kritik grup)
$K(G) = \mathbb{Z}^{n-1} / L_q\mathbb{Z}^{n-1}$ grubuna $G$'nin **kritik grup**u (critical group) denir.
:::

::: lean def:pidm-critical-group
:::

::: theorem thm:pidm-critical-order (Kritik grubun mertebesi) {lean="none: the proof needs the matrix tree theorem, which Mathlib does not have"}
$G$, $n \geq 2$ köşeli bağlantılı bir çizge olsun.

1. Her $q$ köşesi için $\mathbb{Z}^n / L\mathbb{Z}^n \cong \mathbb{Z} \oplus \mathbb{Z}^{n-1}/L_q\mathbb{Z}^{n-1}$.
2. $L_q$ pozitif tanımlıdır, dolayısıyla $\det L_q > 0$.
3. $K(G)$ sonludur, mertebesi $\det L_q$'dur ve $\mathbb{Z}^n / L\mathbb{Z}^n$'nin burulma alt modülüdür. Bu yüzden izomorfizma farkıyla $q$'ya bağlı değildir.
:::

::: proof
1. $s: \mathbb{Z}^n \to \mathbb{Z}$ koordinatları toplasın ve $S_0 = \ker s$ olsun. $s$ örtendir ve $\mathbb{Z}^n = S_0 \oplus \mathbb{Z}e_q$ olur. $L$'nin her sütununun toplamı $0$'dır, dolayısıyla $L\mathbb{Z}^n \subseteq S_0$ ve $\mathbb{Z}^n / L\mathbb{Z}^n \cong S_0 / L\mathbb{Z}^n \oplus \mathbb{Z}$ elde edilir. $q$ koordinatını silen $\delta: S_0 \to \mathbb{Z}^{n-1}$ dönüşümü bir izomorfizmadır, çünkü bu koordinat diğerlerinin toplamının eksilisidir. $L$'nin satırlarının toplamı da $0$'dır, bu yüzden $L$'nin $q$ sütunu diğer sütunların toplamının eksilisidir ve $L\mathbb{Z}^n$, $v \neq q$ olan $Le_v$ sütunlarıyla gerilir. $\delta$, $Le_v$'yi $L_q$'nun $v$ sütununa götürür. Böylece $\delta$, $L\mathbb{Z}^n$'yi $L_q\mathbb{Z}^{n-1}$ üzerine eşler ve $S_0 / L\mathbb{Z}^n \cong \mathbb{Z}^{n-1}/L_q\mathbb{Z}^{n-1}$ olur.

2. $x \in \mathbb{R}^{n-1}$ olsun ve $\hat{x} \in \mathbb{R}^n$, $x$'e $q$ konumunda bir $0$ eklenmiş hâli olsun. O zaman @prop:laplacian-form gereğince $x^{\mathsf T}L_qx = \hat{x}^{\mathsf T}L\hat{x} = \sum_{\text{ayrıtlar } \{i, j\}} (\hat{x}_i - \hat{x}_j)^2 \geq 0$ olur. Toplam $0$ ise $\hat{x}$ her ayrıt boyunca sabittir, dolayısıyla bağlantılı $G$ çizgesi üzerinde sabittir ve $\hat{x}_q = 0$ olduğundan $\hat{x} = 0$ olur. Demek ki $L_q$ pozitif tanımlıdır. Özdeğerleri pozitiftir ve çarpımları $\det L_q$ da pozitiftir.

3. $PL_qQ = \operatorname{diag}(d_1, \dots, d_{n-1})$ Smith normal biçimi olsun. O zaman $\det P \det Q = \pm 1$ olur, yani $d_1 \cdots d_{n-1} = \pm\det L_q \neq 0$ ve @eq:pidm-presented gereğince $K(G) \cong \bigoplus \mathbb{Z}/d_i$ olur; bu, mertebesi $|d_1 \cdots d_{n-1}| = \det L_q$ olan bir gruptur. $\mathbb{Z} \oplus K(G)$ içinde burulma alt modülü $0 \oplus K(G)$'dir. Bir modül izomorfizması burulma alt modülünü burulma alt modülü üzerine eşler, bu yüzden madde 1 gereğince her $q$ için her $K(G)$, $\mathbb{Z}^n / L\mathbb{Z}^n$'nin burulma alt modülüne izomorftur.
:::

@ex:lap-square içindeki köşegenli kare için, ayrıtlar $12$, $23$, $34$, $41$ ve $13$ olsun. $4$ köşesini silmek şunu verir:
$$ L_4 = \begin{pmatrix} 3 & -1 & -1 \\ -1 & 2 & -1 \\ -1 & -1 & 3 \end{pmatrix}, \qquad \det L_4 = 8 , $$
$2$ köşesini silmek de determinantı yine $8$ olan farklı bir matris verir. $L_4$'ün $-1$ elemanları tersinirdir, dolayısıyla $\Delta_1 = 1$ ve $\Delta_2 = 1$ olur. Gerçekten de $1, 2$ satırları ile $2, 3$ sütunlarının minörü $1 + 2 = 3$, $1, 2$ satırları ile $1, 2$ sütunlarının minörü $5$'tir. Böylece $K(G) \cong \mathbb{Z}/8$ olur. @exr:pidm-square-diagonal bunu satır ve sütun işlemleriyle bulur.

::: algorithm alg:pidm-critical (Bir çizgenin kritik grubu) {lean="none: the proof that the method is correct rests on the order of the critical group, which is not in Lean yet"}
Girdi: $1, \dots, n$ köşeli bağlantılı bir $G$ çizgesi, ayrıt listesiyle verilir. Çıktı: $K(G)$'nin $1$'den büyük değişmez çarpanları $d_i$ ve mertebesi.

1. ayrıtlardan $L = D - A$ matrisini kurun ve $n$ köşesinin satırını ve sütununu silin
2. @alg:snf-smith ile $L_n$'nin Smith normal biçimini hesaplayın
3. $1$'den büyük köşegen elemanlarını ve bunların çarpımını döndürün
:::

Adım 2 ve 3 `examples/A6/pidwork` içindedir. Burada `smith` paketinin `StructureOf` işlevi bir sunumun değişmez çarpanlarını döndürür:

```go file=examples/A6/pidwork/pidwork.go region=critical
st := smith.StructureOf(g.Reduced(g.N - 1))
order := big.NewInt(1)
for _, d := range st.Invariant {
    order.Mul(order, d)
}
return st.Invariant, order
```

## Döngüler ve tam çizgeler

::: proposition prop:pidm-cycle (Bir döngünün kritik grubu) {lean="none: the proof needs the Smith form of the reduced Laplacian of the cycle, a long computation that is not in Lean yet"}
$n \geq 3$ için $K(C_n) \cong \mathbb{Z}/n$.
:::

::: proof
$1, 2, \dots, n$ döngüsünün $n$ köşesini silin. $1, \dots, n - 1$ köşeleri bir yol oluşturduğundan $L_n$, köşegeninde $2$, köşegenin hemen üstünde ve altında $-1$ bulunan, başka yerlerde $0$ olan $(n-1) \times (n-1)$ matristir. İlk satırını ve son sütununu silin. Geriye kalan matris köşegeninde $-1$ bulunan bir üst üçgen matristir, dolayısıyla determinantı $\pm 1$'dir ve $\Delta_{n-2} = 1$ olur. Yani $d_1 = \dots = d_{n-2} = 1$. Son satır boyunca açmak, $m$ boyutlu bu üç köşegenli matrisin $t_m$ determinantının $t_1 = 2$ ve $t_2 = 3$ ile $t_m = 2t_{m-1} - t_{m-2}$ sağladığını gösterir; böylece $t_m = m + 1$ ve $\det L_n = n$ olur. Dolayısıyla $d_{n-1} = n$ ve $K(C_n) \cong \mathbb{Z}/n$ olur.
:::

::: proposition prop:pidm-complete (Bir tam çizgenin kritik grubu) {lean="none: the proof needs the Smith form of the reduced Laplacian of the complete graph, a long computation that is not in Lean yet"}
$n \geq 2$ için $K(K_n) \cong (\mathbb{Z}/n)^{n-2}$.
:::

::: proof
$K_n$'nin her köşesinin derecesi $n - 1$'dir, dolayısıyla $L_q = nI - J$ olur ve boyutu $n - 1$'dir; burada $J$ birlerden oluşan matristir. $L_q$'nun her satırının toplamı $(n - 1) - (n - 2) = 1$'dir. Diğer bütün sütunları sütun $1$'e ekleyin. O zaman sütun $1$ tamamen birlerden oluşur ve satır $1$, $(1, -1, \dots, -1)$ olur. Satır $1$'i diğer her $i$ satırından çıkarın: $i$ sütununda bu $(n - 1) - (-1) = n$ verir, sütun $1$'de $0$ verir ve başka yerlerde $-1 - (-1) = 0$ verir. Sonra satır $1$'i temizlemek için sütun $1$'i diğer her sütuna ekleyin. Sonuç, $n - 2$ tane $n$ elemanı olan $\operatorname{diag}(1, n, \dots, n)$ matrisidir ve bu matris Smith normal biçimindedir.
:::

@fig:pidm-critical içindeki resim $K_4$'ü gösterir. Onun $(\mathbb{Z}/4)^2$ grubunun mertebesi $16$'dır.

::: figure fig:pidm-critical {fig=a6-pidm-critical width=0.9}
Solda: $q$ olarak $4$ köşesi seçilmiş $K_4$ tam çizgesi. Ortada: köşegeninde $3$, başka yerlerde $-1$ bulunan indirgenmiş Laplace matrisi $L_4$ ve Smith normal biçimi $\operatorname{diag}(1, 4, 4)$. Sağda: $\mathbb{Z}/4 \oplus \mathbb{Z}/4$ kritik grubu, $16$ elemanlık $4 \times 4$ bir ızgara olarak.
:::

## Kararlı ve kalıcı konfigürasyonlar

$K(G)$ grubunun çiplerle bir modeli vardır. $q$ köşesini hiç ateşlenmeyen ve çipleri toplayan bir çukur olarak tutun. Diğer köşelerdeki bir $c \geq 0$ konfigürasyonu, her $v \neq q$ için $c_v < \deg v$ ise kararlıdır; böylece $q$ dışındaki hiçbir köşe ateşlenemez. $c$'yi kararlı hâle getirmek için, $c_v \geq \deg v$ olan $v \neq q$ köşelerini, böyle köşeler olduğu sürece ateşleyin.

::: proposition prop:pidm-stabilize (Kararlı hâle getirme durur) {lean="none: the proof that chip firing stops needs a potential argument on the graph, a long argument that is not in Lean yet"}
$G$ bağlantılı olsun. Her $c \geq 0$ konfigürasyonundan başlayarak, $c_v \geq \deg v$ olan $v \neq q$ köşelerinin ateşlenmesinden oluşan her dizi sonlu sayıda ateşlemeden sonra durur.
:::

::: proof
Bir dizinin sonsuza kadar sürdüğünü varsayın. $q$'ya ulaşan çipler orada kaldığından, $q$ dışındaki köşeler en çok başlangıçtaki toplam $N$ çipi tutar. Bir $v$ köşesi sonsuz kez ateşlenir. O zaman $v$'nin her $w$ komşusu sonsuz sayıda çip alır. $w \neq q$ ise her an en çok $N$ çip tuttuğundan o da sonsuz kez ateşlenmelidir. $v$'den $q$'ya giden bir yol boyunca, sonsuz kez ateşlenen ve $q$'nun komşusu olan bir köşeye ulaşırız ve her ateşleme $q$'ya bir çip gönderir. O zaman $q$, $N$'den çok çip toplar ve bu imkânsızdır.
:::

Bir dizinin bittiği kararlı konfigürasyon ateşlemelerin sırasına bağlı değildir, her köşenin kaç kez ateşlendiği de bağlı değildir. Bu, Dhar'ın değişmeli özelliğidir [@dhar1990] ve burada ispatlamıyoruz.

::: definition def:pidm-recurrent (Kalıcı konfigürasyon) {lean="none: the definition rests on the fact that stabilization stops, which is not in Lean yet"}
$v \neq q$ köşelerindeki kararlı bir $c$ konfigürasyonuna, şu test başarılı olduğunda *kalıcı* denir: her $c_v$'ye $v$'den $q$'ya giden ayrıt sayısını ekleyin ve kararlı hâle getirin. Test, her $v \neq q$ köşesi tam olarak bir kez ateşlendiğinde başarılıdır.
:::

Bu, Dhar'ın yanma testidir. Ad, $q$'dan başlayan bir yangından gelir. Bir köşe, yangının henüz ulaşmadığı ayrıtlarının sayısı kadar ya da daha fazla çipe sahipse yanar. Yangın her köşeye ulaşırsa $c$ konfigürasyonu kalıcıdır.

::: theorem thm:pidm-recurrent-group (Kalıcı konfigürasyonlar) {lean="none: the proof rests on recurrent configurations and on the order of the critical group, which are not in Lean yet"}
$G$ bağlantılı olsun ve çukuru $q$ olsun. $\mathbb{Z}^{n-1}$ içinde $L_q\mathbb{Z}^{n-1}$'nin her yan kümesi tam olarak bir kalıcı konfigürasyon içerir. Dolayısıyla kalıcı konfigürasyonların sayısı $|K(G)| = \det L_q$'dur.
:::

Teoremi ispatlamıyoruz; bkz. [@biggs1999] ve @exr:pidm-sandpile. Çukuru $4$ köşesi olan $C_4$ döngüsünde kararlı bir konfigürasyon $1, 2, 3$ köşelerinin her birine $0$ ya da $1$ çip koyar. Kalıcı olanlar en çok bir köşesi boş olan dört konfigürasyondur (@exr:pidm-cycle-four); bu, $K(C_4) \cong \mathbb{Z}/4$ ile uyuşur. Köşeleri $0, \dots, 4$, çukuru $4$ köşesi olan $C_5$ üzerinde, $0, 1, 2, 3$ köşelerindeki $(3, 0, 1, 0)$ konfigürasyonu kararlı değildir. $0$ köşesinin bir kez ateşlenmesi onu kararlı olan $(1, 1, 1, 0)$ yapar.

::: check chk:pidm-critical
1. $q$ bir uç köşe olmak üzere, üç köşeli yolun indirgenmiş Laplace matrisini ve kritik grubunu bulun.
2. Çukuru $3$ köşesi olan $K_3$ üzerinde kararlı konfigürasyonları ve kalıcı olanları listeleyin.
3. $G$'nin her köşesini, $q$ dahil, birer kez ateşlemenin her konfigürasyonu olduğu gibi bıraktığını gösterin.
:::
