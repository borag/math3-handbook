---
title: "Hücreleri hesaplamak"
source: content/F8-model-theory/13-o-minimality/09-omin-computing.md
source_hash: "f1ff4191"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hücre ayrışımı teoreminin ispatı bir bilgisayar için yöntem vermez. Polinomların tanımladığı kümeler için ise bir yöntem vardır. Bu kısım $\mathbb{R}^2$ düzlemini ve hepsi $\neq 0$ olan, sonlu sayıda $p_1, \dots, p_m \in \mathbb{Q}[x, y]$ polinomunu ele alır. Çıktı, her $p_i$'nin her hücrede tek bir işareti olan bir ayrışımdır. Daha çok değişken için aynı düşünce tekrar tekrar kullanılır. Bu, Collins'in silindirik cebirsel ayrışımıdır [@collins1975]; ayrıntılı bir anlatım [@basupollackroy2006] içindedir.

## Nerede kesmeli

Birinci eksenin bir $a$ noktası üzerinde hücreleri, $p_i(a, y)$ polinomlarının $y$'ye göre gerçek kökleri verir. $a$ hareket ederken resim ancak bir kök sonsuza giderse ya da iki kök buluşursa değişir. Bu yerleri [[resultant|resültant]] (@def:splf-resultant) bulur.

$c_i \in \mathbb{Q}[x]$, $p_i$'nin $y$'nin bir polinomu olarak katsayılarının en büyük ortak böleni olmak üzere $p_i = c_i(x) \, q_i(x, y)$ yazın. O hâlde $q_i$ ilkeldir (@def:pring-primitive). $P$, $q_1 \cdots q_m$'nin $\mathbb{Q}[x, y]$ içindeki farklı indirgenemez çarpanlarının çarpımı olsun; hiç çarpan yoksa $P = 1$'dir. O zaman $P$, $\mathbb{Q}[x][y]$ içinde ilkeldir ve çok katlı çarpanı yoktur. Gauss lemması (@thm:pring-gauss-lemma) gereğince $\mathbb{Q}(x)[y]$ içinde de çok katlı çarpanı yoktur. Program $P$'yi çarpanlara ayırmadan, en büyük ortak bölenlerle bulur.

$\ell \in \mathbb{Q}[x]$, $P$'nin $y$'nin bir polinomu olarak baş katsayısı, $P'$ de $y$'ye göre türevi olsun. $P$'nin $y$'ye göre derecesi en az $2$ ise $\rho = \operatorname{Res}(P, P') \in \mathbb{Q}[x]$ olsun; bu bir determinant olarak hesaplanır (@exr:splf-sylvester). O alıştırma monik polinomları ele alır. Dereceleri $m$ ve $n$ olan $f$ ve $g$, $a$ ve $b$ ile çarpılırsa iki sayı da $a^n b^m$ ile çarpılır. Demek ki genel olarak da eşittirler. $P$'nin $y$'ye göre derecesi en çok $1$ ise $\rho = 1$ olsun. $P$ ve $P'$ polinomlarının $\mathbb{Q}(x)$'in hiçbir genişlemesinde ortak kökü yoktur, dolayısıyla $\rho \neq 0$'dır.

::: algorithm alg:omin-plane-cells (Düzlemin hücreleri)
Girdi: $\mathbb{Q}[x, y]$ içinde $p_1, \dots, p_m \neq 0$ polinomları. Çıktı: $\mathbb{R}^2$'nin, her $p_i$'nin her hücredeki işaretiyle birlikte, hücrelere bir ayrışımı.

1. $c_i$'leri ve $P$'yi, sonra $s = c_1 \cdots c_m \cdot \ell \cdot \rho$'yu hesaplayın. $s$'nin $a_1 < \dots < a_r$ gerçek kökleri *kesim noktaları*dır. Bunları Sturm teoremiyle, uçları rasyonel olan aralıklarla birbirinden ayırın.
2. Kesim noktalarının arasındaki $r + 1$ aralığın her birinde bir rasyonel nokta seçin. Kesim noktalarıyla birlikte $2r + 1$ örnek noktamız olur.
3. Her $a$ örnek noktası için $P(a, y)$'nin gerçek köklerini bir Sturm zinciriyle sayın ve birbirinden ayırın. $k$ kök varsa $a$ üzerindeki sütunun $2k + 1$ hücresi vardır.
4. Her hücre için her $p_i$'nin, hücrenin bir noktasındaki işaretini hesaplayın. Sütunları döndürün.
:::

::: theorem thm:omin-plane-cells (Algoritma doğrudur)
$I$, kesim noktalarının arasındaki aralıklardan biri olsun. $P(t, y)$'nin gerçek köklerinin $k$ sayısı bütün $t \in I$ için aynıdır ve kökler $t \in I$'nın sürekli yarı cebirsel $f_1 < \dots < f_k$ fonksiyonlarıdır. Bütün bu aralıkların ve kesim noktalarının üzerindeki sütunlar $\mathbb{R}^2$'nin bir ayrışımını oluşturur ve her $p_i$'nin her hücrede tek bir işareti vardır.
:::

::: proof
@lem:omin-fiber-count lemmasını sıralı $\mathbb{R}$ cisminde, $t \in I$ ve $P(t, y) = 0$ olan bütün $(t, y)$'lerin $A$ kümesi için kullanırız. $t_0 \in I$ olsun. O zaman $\ell(t_0) \neq 0$'dır. $P$'nin $y$'ye göre derecesi en az $2$ ise $\rho$'nun determinantı $t_0$'da, $P(t_0, y)$ ile türevinin resültantıdır. Bu $0$ değildir, dolayısıyla $P(t_0, y)$'nin bütün kökleri basittir. Derece $1$ iken tek kök basittir. $t_0$'ın iyi olduğunu gösteririz.

$P(t, y) / \ell(t)$ için @lem:rcfm-root-bound gereğince $I$ üzerinde, bütün köklerin mutlak değerlerini sınırlayan sürekli bir fonksiyon vardır. Demek ki $(t_0, \pm\infty)$ normaldir. $P(t_0, r) \neq 0$ ise $(t_0, r)$'nin çevresindeki bir kutuda $P \neq 0$'dır ve $(t_0, r)$ normaldir.

$P(t_0, r) = 0$ olsun. O zaman $P'(t_0, r) \neq 0$'dır. Pozitif olduğunu varsayalım; o hâlde $(t_0, r)$'nin çevresindeki bir $V \times J$ kutusu üzerinde $P' > 0$'dır. $J$ içinde $u < r < v$ alın. Ortalama değer teoremi gereğince $P(t, y)$, $y$'ye göre artar, dolayısıyla $P(t_0, u) < 0 < P(t_0, v)$ olur. $V$'yi küçülttükten sonra bütün $t \in V$ için $P(t, u) < 0 < P(t, v)$ olur. Demek ki $t \in V$ için $P(t, y)$'nin $(u, v)$ içinde tam olarak bir $h(t)$ kökü vardır. Bunu, $r$'ye istediğimiz kadar yakın $u$ ve $v$ ile yineleyebiliriz, dolayısıyla $h$, $t_0$'da süreklidir. $V$'nin öteki noktalarında akıl yürütme aynıdır. Böylece $(t_0, r)$ normaldir. Şimdi lemma $k$'yi ve $f_1, \dots, f_k$'yi verir.

*$I$ üzerindeki işaretler.* $I$ üzerinde hiçbir $c_i$ $0$ değildir. $q_i$'nin her indirgenemez çarpanı $P$'nin bir çarpanıdır. Demek ki bantlar üzerinde $p_i \neq 0$'dır ve @lem:omin-connected gereğince her bantta tek bir işareti vardır. $Q$, $q_i$'nin indirgenemez çarpanlarının çarpımı olmak üzere $P = QR$ olsun. $f_j$'nin grafiği üzerinde, her noktada $Q$ ve $R$'nin tam olarak biri $0$'dır, çünkü kök basittir. $\{Q = 0\}$ ve $\{R = 0\}$ kümeleri kapalıdır ve grafik tanımlanabilir anlamda bağlantılıdır. Demek ki bunlardan biri grafiğin tamamıdır. O hâlde $p_i$ grafiğin tamamında $0$'dır ya da onun hiçbir noktasında $0$ değildir ve tek bir işareti vardır.

*Bir $a$ kesim noktası üzerindeki işaretler.* $P(a, y)$ polinomu $0$ değildir, çünkü aksi hâlde $a$'nın $\mathbb{Q}$ üzerindeki minimal polinomu, ilkel $P$ polinomunun bütün katsayılarını böler. Demek ki sütun sonlu sayıda noktadan ve aralıktan oluşur. $c_i(a) = 0$ ise $p_i$ sütun üzerinde $0$'dır. Aksi hâlde $p_i(a, y)$'nin her kökü $P(a, y)$'nin bir köküdür ve $p_i(a, y)$'nin her aralıkta tek bir işareti vardır.
:::

## Kesin sayılar

Bir $a$ kesim noktası sık sık irrasyoneldir. Program onu, karesiz bir $q \in \mathbb{Q}[x]$ polinomu ile $q$'nun tam olarak bir kökünü, yani $a$'yı içeren bir $(u, v)$ aralığından oluşan bir ikili olarak saklar. Algoritmanın gerektirdiği tek şey, $g \in \mathbb{Q}[x]$ için $g(a)$'nın işaretidir. $g$ ile $q$'nun en büyük ortak böleninin $(u, v)$ içinde bir kökü varsa işaret $0$'dır. Aksi hâlde $g(a) \neq 0$'dır. O zaman aralığı, $g$'nin $[u, v]$ içinde kökü kalmayana kadar ikiye bölün ve $g(v)$'nin işaretini alın. Kökler Sturm teoremiyle sayılır, dolayısıyla hiçbir yaklaşık sayı kullanılmaz.

$P(a, y)$'nin katsayıları $g(a)$ sayılarıdır ve program $g$'yi $q$ modülüne göre saklar. Sturm zincirinde önce, $a$'da $0$ olan baş katsayıları atar. Kesirler olmadan bölmek için bir baş katsayının karesiyle çarpar ve bu hiçbir işareti değiştirmez.

Program, Bölüm 6'nın Sturm zincirlerinin üzerine kurulmuş olarak `examples/F8/cad` içindedir. Bu fonksiyon sütunları dolaşır. `Cuts`'ın iki değeri, $s$'nin karesiz kısmı ve $P$ polinomudur.

```go file=examples/F8/cad/omin_cells.go region=decompose
// Decompose returns the columns of a cell decomposition of the plane, from
// left to right. On each cell the sign of each polynomial in ps is constant.
func Decompose(ps []Poly2) []Column {
    cut, p := Cuts(ps)
    iv := rcf.Isolate(cut)
    if len(iv) == 0 {
        return []Column{column(Rational(new(big.Rat)), 1, ps, p)}
    }
    cs := []Column{column(Rational(iv[0].Lo), 1, ps, p)}
    for _, i := range iv {
        cs = append(cs, column(&Alg{cut, i.Lo, i.Hi}, 0, ps, p))
        cs = append(cs, column(Rational(i.Hi), 1, ps, p))
    }
    return cs
}
```

## İki eğri

::: example ex:omin-circle-cubic (Çember ve üçüncü dereceden eğri)
Çember için $P = y^2 + x^2 - 1$ ve $P' = 2y$'dir. Resültant $4(x^2 - 1)$'dir. Kesim noktaları $-1$ ve $1$'dir ve sütunların $1, 3, 5, 3, 1$ hücresi vardır. Bunlar Kısım 13.1'deki $13$ hücredir.

$y^2 = x^3 - x$ eğrisi için $P = y^2 - x^3 + x$ ve $\rho = -4(x^3 - x)$'tir. Kesim noktaları $-1$, $0$ ve $1$'dir. Eğrinin $x$ üzerinde ancak ve ancak $x^3 - x \geq 0$ ise noktaları vardır ve bu, $[-1, 0]$ ve $[1, \infty)$ üzerinde geçerlidir. Sütunlarda sırasıyla $1, 3, 5, 3, 1, 3, 5$ hücre, toplam $21$ hücre vardır. @fig:omin-cubic onları gösterir.
:::

::: figure fig:omin-cubic {fig=f8-omin-cubic width=0.8}
$y^2 = x^3 - x$ eğrisi için düzlemin $21$ hücresi. Eğri, kesim noktaları üzerindeki üç noktadan ve dört yaydan oluşur. Alttaki sayılar her sütunun hücrelerini sayar. Resim hücrelerin pencerenin dışında kalan kısımlarını göstermez.
:::

Program işaretleri de toplar: $y^2 - x^3 + x$'in $0$ olduğu hücreler $3 - 4 = -1$ Euler karakteristiğini verir. Çember ve kapalı disk için $0$ ve $1$ verir.

Ayrışım her zaman en küçük ayrışım değildir. $p_1 = y^2 + 1$ ve $p_2 = y^2 + 1 + x$ için $P = p_1 p_2$ polinomunun $x = 0$'da çift katlı $\pm i$ kökleri vardır. Demek ki orada hiçbir gerçek kök değişmediği hâlde $0$ bir kesim noktasıdır. Sütunların $5, 3, 1, 1, 1$ hücresi vardır. Bu kesim noktası olmadan $9$ hücre yeterlidir.

::: check chk:omin-computing

1. $xy = 1$ hiperbolü için kesim noktalarını ve hücre sayılarını bulun. $s$'nin hangi çarpanı kesim noktasını verir?
2. Algoritma neden $c_i$ çarpanlarını gerektirir? $x(y - 1)$ polinomuna bakın.
3. $p_1, \dots, p_m$ üzerindeki işaret koşullarıyla verilen iki kümenin ayrık olup olmadığına program nasıl karar verebilir?
:::
