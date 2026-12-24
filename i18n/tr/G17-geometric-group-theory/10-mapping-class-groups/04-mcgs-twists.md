---
title: Dehn burguları
source: content/G17-geometric-group-theory/10-mapping-class-groups/04-mcgs-twists.md
source_hash: "675d2636"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:mcgs-twist (Dehn burgusu)
$a$, $S$ içinde bir eğri olsun. $A$ dairesel halkasından $a$'nın bir komşuluğuna giden, yönlendirmeyi koruyan ve $S^1 \times \{ \frac12 \}$ kümesini $a$'ya gönderen bir $\varphi$ homeomorfizması seçin. Bu komşulukta $\varphi T \varphi^{-1}$, dışarıda ise özdeşlik olan dönüşümün sınıfına **Dehn burgusu** (Dehn twist) denir ve bu sınıf $T_a$ ile gösterilir. Buradaki $T$, @eq:mcgs-model-twist ile verilen dönüşümdür.
:::

$a$ için bir yön gerekmez: $a$'ya gelen herkes sola döner, bir kez çevresini dolanır ve yoluna devam eder (@fig:mcgs-twist). Formüllerle söylersek, $(\theta, t) \mapsto (-\theta, 1 - t)$ yönlendirmeyi korur ve $T$ ile değişmelidir. İzotop eğrilerin burgusu aynıdır. $a$, en çok bir işaretli nokta içeren bir diski sınırlıyorsa @lem:mcgs-alexander gereğince $T_a = 1$ olur.

::: figure fig:mcgs-twist {fig=g17-mcgs-twist width=0.9}
(a) Bir $c$ eğrisinin iki kolu $a$'yı keser. (b) $T_a(c)$'nin kolları. İkisi de $a$'da sola döner ve dairesel halkanın çevresini bir kez dolanır.
:::

$f \in \operatorname{Mod}(S)$ için $f\varphi$ dönüşümü $f(a)$'nın bir komşuluğunu betimler. Bu yüzden $(f\varphi) T (f\varphi)^{-1} = f(\varphi T \varphi^{-1})f^{-1}$ eşitliği şunu verir:
$$ T_{f(a)} = f\, T_a\, f^{-1} . $$ {#eq:mcgs-conjugation}

::: example ex:mcgs-torus-twists (Simit)
$\mathbb{T}$ üzerinde $b$ eğrisi sağa doğru gider ve $a$ ile karşılaşır. Sola döner, yani $a$ boyunca yukarı çıkar ve $T_a(b) = a + b$ olur. $a$ eğrisi yukarı doğru gider ve $b$'de sola, $b$'nin yönünün tersine döner, bu yüzden $T_b(a) = a - b$ olur. Böylece @thm:mcgs-torus gereğince şunu elde ederiz:
$$ T_a = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}, \qquad T_b = \begin{pmatrix} 1 & 0 \\ -1 & 1 \end{pmatrix} . $$ {#eq:mcgs-torus-twists}
:::

::: proposition prop:mcgs-twist-formula (Burgular ve kesişmeler) {lean="none: not in Mathlib"}
$a, b, c$, $S$ içinde eğriler ve $k \in \mathbb{Z}$ olsun. O zaman şunlar geçerlidir:
$$ i(T_a^k(c), b) \geq |k|\, i(a, b)\, i(a, c) - i(b, c), \qquad i(T_a^k(b), b) = |k|\, i(a, b)^2 . $$ {#eq:mcgs-twist-formula}
:::

::: proof
*Plan.* $T_a^k(c)$'yi çizeriz ve onun $b$ ile $a$ yakınındaki kesişmelerinin birbirini götüremeyeceğini evrensel örtüde gösteririz.

*İndirgemeler.* $S$'nin yönlendirmesini ters çevirirsek $T_a$, $T_a^{-1}$ olur, bu yüzden $k \geq 1$ olsun ($k = 0$ durumu açıktır). $i(a, b) = 0$ ise $b$'yi $a$'nın dairesel halkasının dışına kaydırın. O zaman $T_a^k(b) = b$ olur ve her iki iddia da geçerlidir. $i(a, c) = 0$ ise birinci iddia geçerlidir. Bu yüzden üç eğrinin hepsi aşikâr olmayan eğriler olsun ve $i(a, b), i(a, c) \geq 1$ olsun. @lem:mcgs-tight-family gereğince bunların ikişer ikişer gergin olduğunu varsayabiliriz. $c$, $b$'ye izotop ise $c$ olarak $b$'nin paralel bir kopyasını alırız.

*Resim.* $a$'nın dairesel halkasını o kadar ince seçin ki $b$ ve $c$ onu $\{ \theta \} \times [0, 1]$ liflerinde geçsin ve $b \cap c$ dışarıda kalsın. $e = T_a^k(c)$ olsun. Dairesel halkada $c$'nin her lifi bir sarmala dönüşür ve bu sarmal $b$'nin her lifiyle $k$ noktada kesişir. Böylece $e$ ile $b$'nin $N = k\, i(a, b)\, i(a, c)$ iç kesişmesi vardır, dış kesişmeleri ise $c$ ile $b$'nin $i(b, c)$ kesişmesidir. $T_a^k(a) = a$ olduğundan $e$ ve $a$ eğrileri gergindir.

*Yükseltmeler.* Dairesel halkanın $S'$'nin evrensel örtüsündeki ters görüntüsü ayrık şeritlerden oluşur. Gerginlik gereğince $e$'nin bir $\tilde e$ yükseltmesi ve $b$'nin bir $\tilde b$ yükseltmesi her şeridi ve onun iki sınır doğrusunun her birini en çok bir kez geçer. İddia: $x$ ve $y$, $\tilde e \cap \tilde b$ kümesinin $\tilde e$ boyunca ardışık noktaları ise ikisi birden iç kesişme değildir.

İkisinin de iç kesişme olduğunu varsayalım. Bir sarmal bir lifle bir şeritte en çok bir kez kesişir, bu yüzden $x$ ve $y$ farklı şeritlerdedir. $D$, $\tilde e$'nin $x$'ten $y$'ye giden yayı ile $\tilde b$'nin $x$'ten $y$'ye giden yayı arasındaki disk olsun. Bir şeridin $D$ ile kesişen bir sınır doğrusu, iki yayın her birini bir kez keser. Böylece bu doğrular $D$'yi $x$'te bir üçgene, $y$'de bir üçgene ve bunların arasındaki karelere ayırır. $x$'teki üçgen bir lif ile bir sarmal arasındadır. $e$ sola döndüğünden, $x$'ten $\tilde e$ boyunca ayrılan bir yürüyüşçünün sağında $D$ vardır. Aynı şekilde, $y$'den $x$'e doğru ayrılan bir yürüyüşçünün de sağında $D$ vardır. Ama bu yürüyüşçü öbür yönde gider, bu yüzden $D$ solundadır. Bu bir çelişkidir.

*Sayma.* $e$ ile $b$'nin iki kesişmesi aynı $\tilde e, \tilde b$ ikilisinin kesişmelerine yükseliyorsa onları aynı sınıfa koyun. İddia gereğince bir sınıftaki iç kesişmelerin sayısı, dış kesişmelerin sayısından en çok bir fazladır. $\neq 1$ olan bir güverte dönüşümü hem $\tilde e$'yi hem $\tilde b$'yi koruyorsa ikilinin kesişmeleri bir periyotla tekrarlanır ve o zaman sınıfta iç kesişmelerin sayısı en çok dış kesişmelerin sayısı kadardır. Şimdi $e$ ile $b$ gergin oluncaya kadar $e$'yi ikigenlerin üzerinden itin. Her itme bir sınıfın iki kesişmesini yok eder. Sonunda, @thm:mcgs-bigon ispatı gereğince her sınıfta en çok bir kesişme vardır, periyodu olan bir sınıfta ise hiç yoktur. Bir sınıftaki parite değişmez. Böylece $m$ iç ve $n$ dış kesişmesi olan bir sınıftan geriye en az $m - n$ kesişme kalır. Bütün sınıflar üzerinden toplam $i(e, b) \geq N - i(b, c)$ olur.

$b$'ye paralel $c$ için bu, $i(e, b) \geq k\, i(a, b)^2$ demektir. Resimde tam bu sayıda kesişme vardır, bu yüzden eşitlik geçerlidir.
:::

::: corollary cor:mcgs-twist-facts (Eşit burgular ve değişmeli burgular) {lean="none: not in Mathlib"}
1. $a$ aşikâr değilse $T_a$'nın mertebesi sonsuzdur.
2. Esaslı $a, b$ eğrileri için ancak ve ancak $a$ ve $b$ izotop ise $T_a = T_b$ olur.
3. Ancak ve ancak $i(a, b) = 0$ ise $T_aT_b = T_bT_a$ olur.
:::

::: proof
1. $a$ esaslı ise @lem:mcgs-partner ile $i(a, b) \geq 1$ olan bir $b$ alın. $k \neq 0$ için $i(T_a^k(b), b) \neq 0 = i(b, b)$ olur, bu yüzden $T_a^k \neq 1$ olur. $a$ çevresel ise hiçbir eğri onu kesmez. O zaman $S$'nin her sınır çemberine bir delikli bir simit yapıştırın. $S$'nin dönüşümleri özdeşlikle daha büyük yüzeye genişler ve orada $a$ esaslıdır.
2. $a, b$ izotop olmasın. $i(a, b) \geq 1$ ise $T_a(b) \neq b = T_b(b)$ olur. $i(a, b) = 0$ ise @lem:mcgs-partner içindeki madde 2 ile verilen $c$'yi alın. O zaman $T_a(c) \neq c = T_b(c)$ olur.
3. $i(a, b) = 0$ ise burgular ayrık dairesel halkalarda yaşar, bu yüzden değişmelidirler. Tersine, burgular değişmeli ve $i(a, b) \geq 1$ olsun; o zaman her iki eğri de esaslıdır. @eq:mcgs-conjugation gereğince $T_a(b)$ etrafındaki burgu $T_aT_bT_a^{-1} = T_b$ olur, bu yüzden madde 2 gereğince $T_a(b)$, $b$'ye izotoptur. Ama $i(T_a(b), b) = i(a, b)^2 \neq 0$ olur.
:::

::: proposition prop:mcgs-braid-relation (Örgü bağıntısı) {lean="none: not in Mathlib"}
$i(a, b) = 1$ olsun. O zaman $T_aT_b(a) = b$ olur ve şu geçerlidir:
$$ T_aT_bT_a = T_bT_aT_b . $$ {#eq:mcgs-braid-relation}
:::

::: proof
$a$ ve $b$ bir kez kesişsin ve $b \cdot a = 1$ olsun. $a \cup b$'nin bir $N$ komşuluğu bir delikli bir simittir ve içi $\mathbb{T} \setminus \{ 0 \}$ olur. Bu yüzden @prop:mcgs-torus-curves gereğince $\mathbb{Z}^2$ içindeki sınıf, $N$ içindeki bir eğriyi izotopi farkıyla belirler. @eq:mcgs-torus-twists gereğince $T_b(a) = a - b$ ve $T_a(a - b) = a - (a + b) = -b$ olur. Böylece $T_aT_b(a) = b$ olur (@fig:mcgs-braid). @eq:mcgs-conjugation gereğince $T_b = (T_aT_b)T_a(T_aT_b)^{-1}$ olur ve iddia budur.
:::

::: figure fig:mcgs-braid {fig=g17-mcgs-braid width=1.0}
Köşelerinde bir delik olan bir kare olarak çizilmiş, bir delikli bir simit. (a) $a$ ve $b$ eğrileri. (b) Eğimi $-1$ olan $T_b(a)$ görüntüsü. (c) $T_aT_b(a)$ eğrisi; bu, öbür yönle alınan $b$'dir.
:::

Simit üzerinde her iki taraf da karesi $-1$ olan $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ matrisidir. Böylece her yüzeyde $(T_aT_bT_a)^2$, $a$'yı $a$'ya gönderir ve yönünü ters çevirir. $\operatorname{Mod}(\mathbb{T})$ içinde ayrıca $(T_aT_b)^6 = (T_aT_bT_a)^4 = 1$ elde ederiz.

$\pi_1(\mathbb{T} \setminus \{ 0 \})$ grubu $a$ ve $b$ üzerinde serbesttir. Eşlenik alma farkıyla bir eğri devirli bir kelimedir ve burgular harflerin yerine başka harfler koyar. Programda büyük harf ters anlamına gelir.

::: algorithm alg:mcgs-twist (Kelimeler üzerinde burgular)
**Girdi:** $\mathbb{T} \setminus \{ 0 \}$ içindeki bir eğrinin devirli $w$ kelimesi. **Çıktı:** $T_a(w)$ ve $T_b(w)$ kelimeleri.

1. $T_a$ için $b$'nin yerine $ba$, $T_b$ için $a$'nın yerine $ab^{-1}$ koyun; ters harflerin yerine de ters kelimeleri koyun.
2. Birbirinin tersi olan komşuları sadeleştirin, son harfi ilk harfle de sadeleştirin.
:::

```go file=examples/G17/mapping_class/twist.go region=twist
// The images of the letters under the twists. A capital letter is the inverse of the small one.
var (
    TwistA = map[byte]string{'a': "a", 'A': "A", 'b': "ba", 'B': "AB"}
    TwistB = map[byte]string{'b': "b", 'B': "B", 'a': "aB", 'A': "bA"}
)

// Apply replaces each letter of the cyclic word w by its image and cancels.
func Apply(image map[byte]string, w string) string {
    out := Substitute(image, w)
    for len(out) > 1 && out[0] == out[len(out)-1]^32 {
        out = out[1 : len(out)-1]
    }
    return out
}

// Substitute does the same for a word that is not cyclic.
func Substitute(image map[byte]string, w string) string {
    var out []byte
    for i := range len(w) {
        for _, c := range []byte(image[w[i]]) {
            if n := len(out); n > 0 && out[n-1] == c^32 {
                out = out[:n-1]
            } else {
                out = append(out, c)
            }
        }
    }
    return string(out)
}
```

Bir eğri için indirgenmiş devirli kelimenin $b^{\pm1}$ harfleri $a$ ile kesişmeleri, $a^{\pm1}$ harfleri de $b$ ile kesişmeleri sayar. $a$ kelimesi $T_b^{-1}$ altında $ab$, $T_aT_b^{-1}$ altında $aba$ olur. Sonraki adım, sınıfı $5a + 3b$ olan $ababaaba$ kelimesini verir.

::: check chk:mcgs-twists
1. Simit üzerinde $T_a^3(b)$ ve $T_a^{-1}(b)$'yi hesaplayın ve @eq:mcgs-twist-formula ile verilen formülü kontrol edin.
2. $i(a, b) = 3$ olsun. $T_a^2(b)$ ile $b$'nin en az kaç kesişmesi vardır?
:::
