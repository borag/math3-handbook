---
title: "İndeks p'ye bölündüğünde"
source: content/T2-algebraic-number-theory/04-ramification/04-ramk-dedekind-criterion.md
source_hash: "ea34d400"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:ramk-kummer-dedekind, kullanılabilmesi için önce $a$'nın indeksini ister. İndeksi hesaplamak için Bölüm 2'nin birçok aday üzerinden yaptığı aramaya ihtiyacımız vardı. Dedekind, soruyu $f(x)$ polinomunun kendisinin, tek bir bölmeyle yanıtladığını buldu. Bu kısımda onun testini ispatlıyor ve testin her üreteç için başarısız olduğu bir cisimle karşılaşıyoruz.

## Dedekind ölçütü

Gösterimi koruyoruz: $f(x)$, $a \in \mathcal{O}_K$'nin minimal polinomudur, $K = \mathbb{Q}(a)$'dır ve şu geçerlidir:
$$ f(x) = h_1(x)^{e_1} \cdots h_r(x)^{e_r} + p\,u(x) , $$ {#eq:ramk-criterion-setup}
burada $h_i(x)$'ler katsayıları tam sayı olan monik polinomlardır ve $\bar h_i(x)$ indirgemeleri indirgenemez ve birbirinden farklıdır.

::: theorem thm:ramk-criterion (Dedekind ölçütü) {lean="none: Mathlib does not have the criterion of Dedekind in this form, and the proof is a long computation with polynomials over the field with p elements"}
$p$ asalı $[\mathcal{O}_K : \mathbb{Z}[a]]$ indeksini ancak ve ancak bir $i$ için hem $e_i \geq 2$ ise hem de $\mathbb{F}_p[x]$ içinde $\bar h_i(x)$, $\bar u(x)$'i bölüyorsa böler.
:::

Demek ki **Dedekind ölçütü** (Dedekind's criterion) yalnızca tekrarlanan çarpanlara bakar. $\bar f(x)$'in böyle bir çarpanı yoksa $p$ indeksi bölmez. Teorem, cevabın $h_i(x)$ yükseltmelerinin seçimine bağlı olmadığını da gösterir.

::: proof
$R = \mathbb{Z}[a]$ ve $P(x) = h_1(x)^{e_1} \cdots h_r(x)^{e_r}$ olsun, öyle ki $P(a) = -p\,u(a)$ olur.

*Koşul yeterlidir.* $e_1 \geq 2$ olsun ve $\bar h_1(x)$, $\bar u(x)$'i bölsün. $Q(x) = P(x)/h_1(x)$ ve $z = Q(a)/p$ koyun. $Q(x)$ polinomu moniktir ve derecesi $n$'den küçüktür. Demek ki $1, a, \dots, a^{n-1}$ tabanında $z$ sayısının bir koordinatı $1/p$'dir ve $z \notin R$ olur. $z$'nin $K$'nin bir tam sayısı olduğunu gösteriyoruz. $M = pR + h_1(a)R$ olsun. O zaman şu geçerlidir:
$$ z \cdot p = Q(a) \in M , \qquad z \cdot h_1(a) = P(a)/p = -u(a) \in M . $$
Birincisi, $e_1 \geq 2$ olduğu, dolayısıyla $h_1(x)$, $Q(x)$'i böldüğü için geçerlidir. İkincisi, $u(x)$, $p\mathbb{Z}[x]$'teki bir polinom farkıyla, $h_1(x)$ çarpı bir polinom olduğu için geçerlidir. Demek ki $zM \subseteq M$ olur. $M$ grubu sonlu üreteçlidir, $0$ değildir ve bir cismin içindedir. Demek ki $\mathbb{Z}[z]$ üzerinde sadık bir modüldür ve $z$, $\mathbb{Z}$ üzerinde tamdır (A7, @thm:intx-integral-criteria). Şimdi $z \in \mathcal{O}_K$, $z \notin R$ ve $pz \in R$'dir. $\mathcal{O}_K/R$ grubunun mertebesi $p$ olan bir elemanı vardır, dolayısıyla $p$ onun mertebesini böler.

*Koşul gereklidir.* $p$'nin indeksi böldüğünü, ama her $i$ için ya $e_i = 1$ olduğunu ya da $\bar h_i(x)$'in $\bar u(x)$'i bölmediğini varsayalım. Cauchy teoremi gereğince $z \notin R$ ve $pz \in R$ olan bir $z \in \mathcal{O}_K$ vardır. $\mathfrak{c} = \{s \in R : sz \in R\}$ olsun. Bu, $R$'nin $p$'yi içeren ve $1$'i içermeyen bir idealidir. Demek ki $R$'nin, $p \in M$ olan bir $M$ maksimal idealinin içindedir. @thm:ramk-kummer-dedekind ispatının 2. adımındaki gibi, bu kez $R/pR \cong \mathbb{F}_p[x]/(\bar f(x))$'e uygulanınca, bir $i$ için $M = pR + h_i(a)R$ olur. $R_M$ yerel halkasının maksimal idealinin esas olduğunu gösteriyoruz.

- $e_i = 1$ olsun ve $Q(x) = P(x)/h_i(x)$ koyun. O zaman $\bar h_i(x)$, $\bar Q(x)$'i bölmez, dolayısıyla $Q(a) \notin M$ olur. $h_i(a)Q(a) = -p\,u(a)$'dan $h_i(a) \in pR_M$ elde ederiz. Demek ki maksimal ideali $p$ üretir.
- $e_i \geq 2$ olsun. O zaman $\bar h_i(x)$, $\bar u(x)$'i bölmez, dolayısıyla $u(a) \notin M$ olur. $p\,u(a) = -P(a)$'dan $p \in h_i(a)R_M$ elde ederiz. Demek ki maksimal ideali $h_i(a)$ üretir.

Her iki durumda da $R_M$'nin maksimal idealini tek bir eleman üretir. $R$ halkası Noether halkasıdır, dolayısıyla $R_M$ bir yerel Noether bölgesidir. A7, @lem:dede-powers gereğince sıfırdan farklı idealleri maksimal idealinin kuvvetleridir. Demek ki boyutu $1$'dir, bir ayrık değerleme halkasıdır ve tam kapalıdır (A7, @thm:dede-dvr). $z$ sayısı $R_M$ üzerinde tamdır ve onun kesirler cismi $K$'dedir, dolayısıyla $w \in R$ ve $s \in R \setminus M$ ile $z = w/s$ olur. O zaman $sz = w \in R$, dolayısıyla $s \in \mathfrak{c} \subseteq M$ olur. Bu bir çelişkidir.
:::

::: example ex:ramk-criterion-pure (3'te saf kübik polinomlar)
$m$ küpsüz ve $m > 1$ olmak üzere $f(x) = x^3 - m$ olsun. $m^3 \equiv m$ olduğundan bu, $3$ modülünde $(x - m)^3$'tür. Burada
$$ x^3 - m = (x - m)^3 + 3u(x) , \qquad u(x) = mx^2 - m^2x + \frac{m^3 - m}{3} , $$
olur ve $\bar h_1(x) = x - m$, ancak ve ancak $u(m) = (m^3 - m)/3$, $3$'e bölünürse $\bar u(x)$'i böler. Demek ki $3$, ancak ve ancak $m^3 \equiv m \pmod 9$ ise, yani $m \equiv 0, 1$ ya da $8 \pmod 9$ ise $\sqrt[3]{m}$'nin indeksini böler. $m = 2$ için indeks $3$ ile aralarında asaldır. $m = 10$ için değildir ve ispat, eksik olan $z = (\theta - 10)^2/3$ tam sayısını üretir. Bu, Bölüm 2'deki $(1 + \theta + \theta^2)/3$ tam sayısından $\mathbb{Z}[\theta]$'nın $33 - 7\theta$ elemanı kadar farklıdır.
:::

## İyi bir üreteci olmayan bir cisim

$p$, $a$'nın indeksini bölüyorsa cismin başka bir üretecini deneyebiliriz. $\sqrt[3]{10}$ için bu yardımcı olur, çünkü $b = (1 + \theta + \theta^2)/3$ ile $\mathcal{O}_K = \mathbb{Z}[b]$'dir (@ex:nfld-power-basis). Dedekind, hiçbir şeyin yardımcı olmadığı bir cisim buldu [@dedekind1878].

$a$, $x^3 - x^2 - 2x - 8$'in bir kökü ve $K = \mathbb{Q}(a)$ olsun. @ex:nrmd-dedekind gereğince $c = (a^2 + a)/2$ ile $1, a, c$ bir tam tabandır ve $d_K = -503$'tür. Ölçüt, $a$'nın indeksinin çift sayı olduğunu doğrular: $2$ modülünde polinom $x^2(x + 1)$'dir ve
$$ x^3 - x^2 - 2x - 8 = x^2(x + 1) + 2(-x^2 - x - 4) , $$
olur; burada $x$, $x^2 + x$'i böler. Demek ki $2$'yi $a$ ile çarpanlarına ayıramayız. Doğrudan $\mathcal{O}_K$ içinde hesap yapıyoruz.

::: proposition prop:ramk-no-power-basis (Dedekind'in kübik cismi) {lean="none: the cubic field of Dedekind needs explicit computations of its integers and of the splitting of 2, which Mathlib does not have"}
$K$ yukarıdaki cisim olsun.

1. $2$ asalı $K$'de tam parçalanır.
2. $b \in \mathcal{O}_K$ ve $K = \mathbb{Q}(b)$ ise $b$'nin indeksi çift sayıdır. Demek ki $K$'nin kuvvetlerden oluşan tam tabanı yoktur.
:::

::: proof
1. $a^3 = a^2 + 2a + 8$'den şu çarpımları elde ederiz:
$$ a^2 = 2c - a , \qquad ac = 4 + 2c , \qquad c^2 = 6 + 2a + 3c . $$ {#eq:ramk-dedekind-table}
$2$ modülünde bunlar $a^2 = a$, $ac = 0$ ve $c^2 = c$'dir. Demek ki $\mathcal{O}_K$'den $\mathbb{F}_2$'ye bir homomorfizmayı, $a$ ve $c$'nin $\mathbb{F}_2$'de çarpımı $0$ olan değerleri verir. $(a, c)$ değerleri $(0, 0)$, $(1, 0)$ ve $(0, 1)$'dir. Bu üç homomorfizmanın çekirdekleri, normu $2$ olan üç farklı asaldır. $[K : \mathbb{Q}] = 3$ olduğundan @thm:ramk-fundamental başkalarına yer bırakmaz ve bütün $e_i$ ve $f_i$'ler $1$'dir.
2. $b$'nin indeksinin tek sayı olduğunu varsayalım. @thm:ramk-kummer-dedekind gereğince $b$'nin minimal polinomunun $2$ modülünde, derecesi $1$ olan üç farklı çarpanı vardır. Ama $\mathbb{F}_2[x]$'te derecesi $1$ olan yalnızca iki monik polinom vardır: $x$ ve $x + 1$.
:::

Argüman @fig:ramk-index içindedir ve onda $2$'ye özgü hiçbir şey yoktur.

::: figure fig:ramk-index {fig=t2-ramk-index width=0.85}
İndeksin neden her zaman çift sayı olduğu. Cismin, normu $2$ olan üç asalı vardır ve indeksi tek sayı olan bir $b$ tam sayısı, onları $\mathbb{F}_2$'de üç farklı köke gönderirdi. Yalnızca iki eleman vardır, dolayısıyla iki asal $b$'yi aynı elemana gönderir.
:::

Bir $p$ asalı, derecesi $n > p$ olan bir cisimde tam parçalanırsa $p$, $K = \mathbb{Q}(b)$ olan her $b$ tam sayısının indeksini böler. Hensel, her indeksi bölen asalları inceledi [@hensel1894]. Öteki yönde, büyük asallar sorun çıkarmaz. $59$, $73$, $79$ ve $97$ asalları, $2$ gibi, Dedekind'in cisminde tam parçalanır. Bunlar için $a$'nın indeksi $p$ ile aralarında asaldır ve $f(x)$'in üç farklı kökü vardır. $59$ modülünde bunlar $11$, $20$ ve $29$'dur. $59$'dan küçük, tek sayı olan hiçbir asal bu cisimde tam parçalanmaz.

::: check chk:ramk-criterion
1. $x^3 - x - 1$'in bir kökünün indeksinin hiçbir $p \neq 23$ asalına bölünmediğini, sonra da $1$ olduğunu göstermek için ölçütü kullanın.
2. $d \equiv 1 \pmod 4$ olmak üzere $f(x) = x^2 - d$ ve $p = 2$ için, $h_1(x) = x - 1$ ile $u(x)$'i bulun ve ölçütü kuadratik cisimlerle karşılaştırın.
3. $2$ asalı, normları $2$ ve $4$ olan asallarla $(2) = \mathfrak{p}\mathfrak{q}$ olan bir kübik cisimde her indeksi böler mi?
:::
