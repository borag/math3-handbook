---
title: Sağ modüller ve çift modüller
source: content/A6-modules/01-modules-over-rings/03-lmod-right.md
source_hash: "4f0630f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$M_n(k)$ matrisleri sütunlara soldan etki eder. Satırlara ise sağdan etki eder (@fig:lmod-rows-columns): bir $u$ satırı ile bir $A$ matrisinin çarpımı $uA$ satırıdır ve $u(AB) = (uA)B$ olur. Bu kısım ikinci tür modülü ve her iki etkiyi birden taşıyan nesneleri adlandırır.

::: figure fig:lmod-rows-columns {fig=a6-lmod-rows-columns width=0.9}
Tek bir $A$ matrisi, iki etki. Solda: $A$, bir $v$ sütununa soldan etki eder ve $Av$ sütununun elemanları $A$'nın satırlarının $v$ ile çarpımıdır. Sağda: $A$, bir $u$ satırına sağdan etki eder ve $uA$ satırının elemanları $u$'nun $A$'nın sütunlarıyla çarpımıdır. Önce $A$, sonra $B$ uygulanırsa sütunlarda $BAv$, satırlarda $uAB$ elde edilir.
:::

## Sağ modüller ve karşıt halka

::: definition def:lmod-right-module (Sağ modül)
$R$ bir halka olsun. $R$ üzerinde bir **sağ modül** (right module), $M \times R \to M$ çarpımı olan, bu çarpım $(m, r) \mapsto mr$ ile yazılan ve her $r, s \in R$ ile $m, n \in M$ için $(m + n)r = mr + nr$, $m(r + s) = mr + ms$, $m(rs) = (mr)s$ ve $m1 = m$ eşitliklerini sağlayan bir değişmeli grup $M$'dir. Bir sağ $R$-modülü için $M_R$ yazarız.
:::

::: lean def:lmod-right-module
:::

$k^n$ satırları bir sağ $M_n(k)$-modülü oluşturur. $R$ halkası da sağdan çarpmayla kendi üzerinde bir sağ modüldür ve alt modülleri sağ ideallerdir. Matris halkasında sağ idealler, @sec:lmod-left içindeki sol ideallerin sütunlardan oluştuğu gibi satırlardan oluşur. $i$. satır dışında sıfır olan matrislerin kümesi $M_n(k)$'nin bir sağ idealidir ve $k^n$ satırlarının bir kopyasıdır.

Bir sağ modül, başka bir halka üzerinde bir sol modüldür. Tek sorun çarpımın sırasıdır ve bunu $R$'nin çarpımını ters çevirerek gideririz.

::: definition def:lmod-opposite-ring (Karşıt halka)
Bir $R$ halkasının **karşıt halka**sı (opposite ring) $R^{\mathrm{op}}$, $R$ değişmeli grubunun $r * s = sr$ çarpımıyla oluşturduğu halkadır.
:::

::: lean def:lmod-opposite-ring
:::

$*$ çarpımı birleşmelidir, toplam üzerine dağılır ve birimi $1$'dir; yani $R^{\mathrm{op}}$ bir halkadır. $R$ değişmeli ise $R^{\mathrm{op}} = R$ olur.

::: proposition prop:lmod-right-is-left (Sağ modüller, karşıt halka üzerinde sol modüllerdir)
$M$ bir sağ $R$-modülü olsun. O zaman $M$, $r \cdot m = mr$ ile bir sol $R^{\mathrm{op}}$-modülüdür ve her sol $R^{\mathrm{op}}$-modülü bu biçimde ortaya çıkar.
:::

::: proof
Yalnızca 3. aksiyomun denetlenmesi gerekir: $(r * s) \cdot m = m(sr) = (ms)r = r \cdot (s \cdot m)$. Diğer aksiyomlar iki biçimde de aynıdır. Karşıt yön adımları tersine çevirir.
:::

::: lean prop:lmod-right-is-left
:::

Böylece sol modüller hakkındaki her teoremin sağ modüller için bir ikizi vardır ve ikisinden yalnızca birini ispatlarız. Bazı halkalar için karşıt halka yeni bir şey değildir.

::: example ex:lmod-opposites (Karşıt halkalar)
1. Bir grup cebiri için $g \mapsto g^{-1}$, $(gh)^{-1} = h^{-1}g^{-1}$ olduğundan bir $k[G] \to k[G]^{\mathrm{op}}$ izomorfizmasına genişler.
2. Üst üçgen matrisler $T_2(k)$ için, $J = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ olmak üzere $A \mapsto JA^{\mathsf{T}}J$ dönüşümü bir $T_2(k) \to T_2(k)^{\mathrm{op}}$ izomorfizmasıdır. Bir matrisi ters köşegenine göre yansıtır (@fig:lmod-opposite).
3. $M_n(k)$ için devrik, bir $M_n(k) \to M_n(k)^{\mathrm{op}}$ izomorfizmasıdır (@exr:lmod-transpose-op). Bu dönüşümde, $uA$ sağ etkisine sahip bir $u$ satırı, $A^{\mathsf{T}}u^{\mathsf{T}}$ sol etkisine sahip $u^{\mathsf{T}}$ sütunu olur (@fig:lmod-rows-columns).
:::

::: figure fig:lmod-opposite {fig=a6-lmod-opposite width=0.9}
$T_2(k)$ halkası ve karşıt halkası. Solda: $T_2(k)$'nin $e_{11}$, $e_{12}$, $e_{22}$ tabanı üzerindeki çarpımı, satır çarpanı önce gelecek biçimde bir tablo olarak. Sağda: $T_2(k)^{\mathrm{op}}$ tablosu, yani ilk tablonun devriği. Her matrisi ters köşegenine göre yansıtmak $e_{11}$ ile $e_{22}$'nin yerini değiştirir, $e_{12}$'yi sabit bırakır ve ilk tabloyu ikinciye taşır.
:::

$q \mapsto \bar q$ eşlemesi kuaterniyonlar için aynı işi yapar (@exr:lmod-quaternion-op). Bazı halkalar karşıt halkalarına izomorf değildir ve böyle bir halka için sol modüller ile sağ modüller farklı davranabilir.

## Çift modüller

Çoğu zaman bir grup, bir halkanın sol etkisini ve başka bir halkanın sağ etkisini taşır ve bu ikisi birbirini bozmaz.

::: definition def:lmod-bimodule (Çift modül)
$R$ ve $S$ halkalar olsun. $R$ ve $S$ üzerinde bir **çift modül** (bimodule), yani bir $(R, S)$-çift modülü, hem sol $R$-modülü hem sağ $S$-modülü olan ve her $r \in R$, $m \in M$ ile $s \in S$ için $(rm)s = r(ms)$ eşitliğini sağlayan bir değişmeli grup $M$'dir. ${}_R M_S$ yazarız.
:::

::: lean def:lmod-bimodule
:::

::: example ex:lmod-bimodules (Çift modüller)
1. Her $R$ halkası, iki yandan çarpmayla bir $(R, R)$-çift modülüdür. Birleşme özelliği, $(rm)s = r(ms)$ koşuludur. Alt çift modülleri, iki yanlı [[ideal|idealleri]]dir.
2. $k$ üzerindeki $m \times n$ matrisler, $A X B$ matris çarpımlarıyla bir $(M_m(k), M_n(k))$-çift modülü oluşturur.
3. $R \subseteq S$ bir alt halka ise $S$ hem bir $(S, R)$-çift modülü hem bir $(R, S)$-çift modülüdür. Örneğin $\mathbb{H}$, $\mathbb{C} = \mathbb{R} + \mathbb{R}i$ sağdan etki ederek bir $(\mathbb{H}, \mathbb{C})$-çift modülüdür. $\mathbb{C}$ alt halkası bir $(\mathbb{H}, \mathbb{C})$-çift modülü değildir, çünkü $j \cdot 1 = j$, $\mathbb{C}$'de değildir.
:::

Son örnek çift modüllerin bir kullanımını gösterir. $\mathbb{H}$ sol $\mathbb{H}$-modülü, sağ etki yoluyla $\mathbb{C}$ üzerinde $1$ ve $j$ tabanıyla bir vektör uzayıdır, çünkü her kuaterniyon $z, u \in \mathbb{C}$ için $z + ju$ biçimindedir. @sec:lmod-left içindeki $z + wj$ kuaterniyonu $z + j\bar w$'dır, çünkü $jz = \bar z j$ olduğundan $wj = j\bar w$ olur. Bir kuaterniyonla soldan çarpma, $(rm)s = r(ms)$ koşulu gereğince sağ etki için $\mathbb{C}$-doğrusaldır, dolayısıyla $2 \times 2$ karmaşık bir matrisi vardır. Bu, kuaterniyonları @sec:lmod-left içindekilere çok benzeyen $2 \times 2$ karmaşık matrisler olarak verir (@exr:lmod-hamilton) ve Bölüm 13 onlara geri döner.

Bir halkanın merkezi, $Z(R) = \{z : zr = rz \text{ şu değerlerin her biri için: } r \in R\}$ (A4, @def:rng-center), değişmeli bir alt halkadır. Her sol $R$-modülü, $Z(R)$ üzerinde de bir modüldür. Merkezin elemanları $R$'nin bütün elemanlarıyla değişmeli olduğu için, her $z \in Z(R)$ için $m \mapsto zm$ dönüşümü sol $R$-modüllerinin bir homomorfizmasıdır. $M_n(k)$ için merkez skaler matrislerdir, $\mathbb{H}$ için ise $\mathbb{R}$'dir.

::: check chk:lmod-right
1. İkinci satırı $0$ olan $2 \times 2$ matrislerin kümesinin $M_2(k)$'nin bir sağ ideali olduğunu ve sol ideal olmadığını gösterin.
2. $\mathbb{H}^{\mathrm{op}}$ içinde $i * j$ çarpımını yazın.
3. $2 \times 3$ matrisler hangi matris halkası üzerinde matris çarpımıyla bir sol modüldür, hangi halka üzerinde bir sağ modüldür?
:::
