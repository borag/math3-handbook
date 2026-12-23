---
title: Alıştırmalar
source: content/A4-rings/03-domains-fractions/exercises.md
source_hash: "95f334fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:idom-is-domain {level=1}
Bu halkalardan hangileri tamlık bölgesidir? Her cevap için bir gerekçe verin.

1. $\mathbb{Z}/15$ ve $\mathbb{Z}/13$.
2. $(\mathbb{Z}/4)[x]$.
3. $\mathbb{Q} \times \mathbb{Q}$.
4. $a, b \in \mathbb{Z}$ olmak üzere $a + 2bi$ biçimindeki karmaşık sayıların kümesi.
5. Köşegen $2 \times 2$ gerçek matrislerin halkası.
:::

::: exercise exr:idom-char-product {level=1}
1. $\mathbb{Z}/4 \times \mathbb{Z}/6$, $\mathbb{Z}/5 \times \mathbb{Z}/5$ ve $\mathbb{Z} \times \mathbb{Z}/2$ halkalarının karakteristiğini bulun.
2. $R$ ve $S$, karakteristikleri pozitif ve sırasıyla $m$ ile $n$ olan halkalar olsun. $\operatorname{char}(R \times S) = \operatorname{lcm}(m, n)$ olduğunu gösterin.
3. 1\. maddedeki üç halkadan hangileri tamlık bölgesidir?
:::

::: exercise exr:idom-units-sqrt-minus-two {level=1}
$\mathbb{Z}[\sqrt{-2}]$ içinde:

1. tersinir elemanları bulun;
2. normu $2$, normu $3$ ve normu $6$ olan bütün elemanları bulun;
3. $2 + \sqrt{-2} = \sqrt{-2}\,(1 - \sqrt{-2})$ olduğunu gösterin ve $6 = 2 \cdot 3$ ile $6 = (2 + \sqrt{-2})(2 - \sqrt{-2})$ çarpanlara ayrılışlarını, $6$'nın $\mathbb{Z}[\sqrt{-5}]$ içindeki çarpanlara ayrılışlarıyla karşılaştırın.
:::

::: exercise exr:idom-norm-mult {level=2}
1. $(a^2 - db^2)(c^2 - de^2) = (ac + dbe)^2 - d(ae + bc)^2$ özdeşliğini iki tarafı açarak ispatlayın.
2. $d = -1$ alın. $5 = 1^2 + 2^2$ ve $13 = 2^2 + 3^2$ eşitliklerini kullanarak $65$'i iki kare toplamı olarak iki yolla yazın. (İpucu: $(1 + 2i)(2 + 3i)$ ve $(1 + 2i)(2 - 3i)$ çarpımlarını kullanın.)
3. $d = 2$ alın. $7 = 3^2 - 2 \cdot 1^2$ eşitliğini kullanarak $49 = u^2 - 2v^2$ ve $v \neq 0$ olacak şekilde $u$ ve $v$ tam sayılarını bulun.
:::

::: exercise exr:idom-sqrt3-units {level=2}
1. $2 + \sqrt 3$ sayısının $\mathbb{Z}[\sqrt 3]$ halkasının bir tersinir elemanı olduğunu gösterin ve $\mathbb{Z}[\sqrt 3]$ halkasının sonsuz sayıda tersinir elemanı olduğunu çıkarın.
2. $\mathbb{Z}[\sqrt 3]$ içinde normu $-1$ olan hiçbir eleman olmadığını gösterin. (İpucu: $3$ modülünde çalışın.)
3. @prop:idom-sqrt2-units içindeki yöntemle, $\mathbb{Z}[\sqrt 3]$ halkasının tersinir elemanlarının $n \in \mathbb{Z}$ için $\pm(2 + \sqrt 3)^n$ sayıları olduğunu gösterin.
:::

::: exercise exr:idom-finite-char {level=2}
$R$, $n$ elemanlı sonlu bir halka olsun.

1. $\operatorname{char} R$ sayısının pozitif olduğunu ve $n$'yi böldüğünü gösterin. (İpucu: $(R, +)$ grubunda $1$'in toplamsal mertebesi.)
2. $R$, karakteristiği $p$ olan bir tamlık bölgesi olsun. $(R, +)$ grubu için Cauchy teoremini (@thm:act-cauchy) kullanarak, A2'deki vektör uzaylarına başvurmadan, $n$'nin $p$'nin bir kuvveti olduğunu gösterin.
3. $12$ elemanlı ve karakteristiği $6$ olan bir halka bulun.
:::

::: exercise exr:idom-frac-gaussian {level=2}
1. $\mathbb{Q}(i)$ kümesinin $\mathbb{C}$ cisminin bir alt cismi olduğunu ve $\mathbb{Q}(i)$ içindeki her elemanın iki Gauss tam sayısının oranı olduğunu gösterin. @thm:idom-universal içindeki $\Phi : \operatorname{Frac} \mathbb{Z}[i] \to \mathbb{Q}(i)$ dönüşümünün bir izomorfizma olduğunu çıkarın.
2. $\dfrac{3 + 4i}{1 - 2i}$ ve $\dfrac{2 + i}{1 + i}$ sayılarını $r + si$ biçiminde yazın. $\mathbb{Z}[i]$ içinde $1 - 2i$, $3 + 4i$'yi böler mi? $1 + i$, $2 + i$'yi böler mi?
:::

::: exercise exr:idom-frac-x2 {level=2}
$F$ bir cisim olsun ve $R = F[x^2]$, $F[x]$ içinde yalnızca $x$'in çift kuvvetlerini içeren polinomların kümesi olsun.

1. $R$'nin $F[x]$ halkasının bir alt halkası olduğunu, dolayısıyla bir tamlık bölgesi olduğunu gösterin.
2. @cor:idom-smallest-field gereğince $\operatorname{Frac} R$, $f, g \in R$ olmak üzere $F(x)$ içindeki $f/g$ oranlarının $L$ kümesinin bir kopyasıdır. $x \notin L$ olduğunu gösterin.
3. $\operatorname{char} F \neq 2$ olsun. $L$'nin, $h(-x) = h(x)$ koşulunu sağlayan $F(x)$ içindeki $h$ elemanlarının kümesi olduğunu gösterin. (İpucu: $h = f/g$ ifadesinin payını ve paydasını $g(-x)$ ile çarpın.)
:::

::: exercise exr:idom-zp-ideals {level=2}
$p$ bir asal sayı olsun.

1. $\mathbb{Z}_{(p)}$ halkasının sıfırdan farklı her idealinin, tek bir $k \geq 0$ için $p^k\mathbb{Z}_{(p)}$ olduğunu gösterin. (İpucu: @eq:idom-zp-form içinde $k$'si en küçük olan bir eleman alın.)
2. $\mathbb{Z}_{(p)}$ halkasının her idealinin esas ideal olduğunu ve ideallerin bir zincir oluşturduğunu çıkarın.
3. $\mathbb{Z}_{(p)}/p\mathbb{Z}_{(p)}$ halkasının $p$ elemanlı bir cisim olduğunu gösterin.
:::

::: exercise exr:idom-universal-localization {level=3}
$R$ bir tamlık bölgesi olsun ve $S$, $0 \notin S$ olan bir çarpımsal küme olsun. $\varphi : R \to T$, bir değişmeli halka olan $T$'ye giden bir halka homomorfizması olsun ve $S$ içindeki her $s$ için $\varphi(s)$, $T$'nin bir tersinir elemanı olsun.

1. $\Phi(a/1) = \varphi(a)$ eşitliğini $R$ içindeki bütün $a$ için sağlayan tek bir $\Phi : S^{-1}R \to T$ halka homomorfizması olduğunu ve $\Phi(a/s) = \varphi(a)\varphi(s)^{-1}$ olduğunu gösterin.
2. @thm:idom-universal teoreminin neden $S = R \setminus \{0\}$ durumu olduğunu açıklayın.
3. $\mathbb{Z}[\tfrac12]$ halkasından $\mathbb{Z}/5$ halkasına giden halka homomorfizmalarını bulun ve $\mathbb{Z}[\tfrac12]$ halkasından $\mathbb{Z}/4$ halkasına giden hiçbir halka homomorfizması olmadığını gösterin.
:::

::: exercise exr:idom-frobenius-onto {level=3}
$p$ bir asal sayı olsun.

1. $F$, karakteristiği $p$ olan sonlu bir cisim olsun. $F$'nin her elemanının $F$ içinde tek bir $p$. dereceden kökü olduğunu gösterin. @ex:idom-frobenius-f9 içindeki $\mathbb{F}_9$ cisminde $\alpha$'nın küpkökünü bulun.
2. $x$'in $\mathbb{F}_p(x)$ içinde bir $p$. kuvvet olmadığını gösterin. (İpucu: $f^p = xg^p$ eşitliğinde dereceleri karşılaştırın.)
3. Sonsuz $\mathbb{F}_p(x)$ cisminin Frobenius dönüşümünün birebir olduğunu ama örten olmadığını çıkarın.
:::

::: exercise exr:idom-finite-ideals {level=3}
$R$, yalnızca sonlu sayıda ideali olan bir tamlık bölgesi olsun.

1. $R$ içinde $a \neq 0$ için, bir $n \geq 1$ ile $(a^n) = (a^{n+1})$ olduğunu gösterin.
2. $a$'nın tersinir olduğunu, böylece $R$'nin bir cisim olduğunu çıkarın.
3. Sonlu sayıda ideali olan ama cisim olmayan bir halka örneği verin.
:::

::: exercise exr:idom-subrings-q {level=3}
$A$, $\mathbb{Q}$ halkasının bir alt halkası olsun. $A$, $1$'i içerdiği için $\mathbb{Z}$'yi de içerdiğine dikkat edin.

1. $a/b \in A$ en sade biçimde yazılmış olsun. $1/b \in A$ olduğunu gösterin. (İpucu: Bézout teoremini, @thm:bezout, kullanın.)
2. $P$, $1/p \in A$ olan asal $p$ sayılarının kümesi olsun; $S$ de $P$ içindeki asalların çarpımlarının kümesi olsun ve $1$ boş çarpım sayılsın. $S$'nin bir çarpımsal küme olduğunu ve $A = S^{-1}\mathbb{Z}$ olduğunu gösterin.
3. $\mathbb{Q}$ halkasının alt halkalarının, asal sayı kümeleriyle birebir karşılık geldiğini çıkarın. Hangi küme $\mathbb{Z}$'yi, hangisi $\mathbb{Q}$'yu, hangisi $\mathbb{Z}_{(3)}$'ü verir?
:::

::: exercise exr:idom-gauss-fermat {level=4 source=gauss1801}
Gauss, 1801 tarihli *Disquisitiones Arithmeticae* adlı kitabında Fermat teoreminin binom teoremiyle bir ispatını verdi.

1. $a_1, \dots, a_k$, karakteristiği asal $p$ olan bir değişmeli halkanın elemanları olsun. $(a_1 + \dots + a_k)^p = a_1^p + \dots + a_k^p$ olduğunu gösterin.
2. $a = 1 + 1 + \dots + 1$ yazarak, her $a \geq 0$ tam sayısı için $a^p \equiv a \pmod p$ olduğunu çıkarın.
3. Gauss bunun yerine multinom katsayılarını kullandı: $(a_1 + \dots + a_k)^p$ açılımında $a_1^{e_1} \cdots a_k^{e_k}$ teriminin $p!/(e_1! \cdots e_k!)$ katsayısını, bir $e_j$ değeri $p$'ye eşit olmadıkça $p$'nin böldüğünü doğrudan gösterin.
4. $a$ harfli bir alfabe üzerinde, uzunluğu $p$ olan ve en az iki farklı harf içeren dizgileri sayın ve onları devirli kaydırmalara göre gruplayın. $a^p \equiv a \pmod p$ eşitliğini üçüncü kez çıkarın.
:::

::: exercise exr:idom-pell {level=4 source=lenstra2002}
$d > 1$, kare olmayan bir tam sayı olsun.

1. $x^2 - dy^2 = 1$ denkleminin tam sayılardaki çözümlerinin, $\mathbb{Z}[\sqrt d]$ içinde normu $1$ olan $x + y\sqrt d$ elemanları olduğunu ve bunların $\mathbb{Z}[\sqrt d]^{\times}$ grubunda indeksi $1$ ya da $2$ olan bir alt grup oluşturduğunu gösterin.
2. Sayı teorisi cildinin ispatladığı gibi, $u \neq \pm 1$ olan bir tersinir eleman bulunduğunu kabul edin. $\varepsilon > 1$ olan en küçük bir tersinir eleman olduğunu ve tersinir elemanların $n \in \mathbb{Z}$ için $\pm \varepsilon^n$ sayıları olduğunu gösterin.
3. $d = 7$ için $b = 1, 2, 3, \dots$ değerlerini tarayarak $\varepsilon$'u bulun ve normu $-1$ olan hiçbir tersinir eleman olmadığını gösterin.
4. $d = 61$ için $\varepsilon = 29718 + 3805\sqrt{61}$ olduğunu kabul edin. $N(\varepsilon) = -1$ olduğunu kontrol edin ve $x^2 - 61y^2 = 1$ denkleminin pozitif tam sayılardaki en küçük çözümünü bulun.
:::

::: exercise exr:idom-units-compute {level=2 compute=true}
@alg:idom-factor-norm içindeki `quadint` paketini kullanın.

1. $d = 2, 3, 5, 6, 7, 13$ için $\mathbb{Z}[\sqrt d]$ halkasının $\lvert b \rvert \leq 10^5$ olan tersinir elemanlarını listeleyin. $\varepsilon > 1$ olan en küçük tersinir elemanı bulun ve listedeki her tersinir elemanın $\pm \varepsilon^n$ olduğunu kontrol edin.
2. Bu $d$ değerlerinden hangileri için normu $-1$ olan bir tersinir eleman vardır?
3. $d = -5$ için $6$, $9$, $14$ ve $21$ sayılarının çarpanlara ayrılışlarını listeleyin. Bunlardan hangilerinin birden fazla çarpanlara ayrılışı vardır?
:::

## Konuşalım

- Sadeleştirme $\mathbb{Z}$ içinde o kadar doğaldır ki bir teorem olduğunu unutmak kolaydır. Okul cebirinde sadeleştirmeyi nerelerde kullandığınızı bir arkadaşınızla konuşun ve bu adımlardan hangilerinin $6$ modülünde bozulduğunu tartışın.
- Sonlu bir tamlık bölgesinin cisim olduğunu gösteren ispat tersi bulmaz. $a^{-1}$'in uygulamada $\mathbb{Z}/p$ içinde ve $\mathbb{F}_9$ içinde nasıl bulunacağını konuşun.
- Rasyonel sayıların, rasyonel fonksiyonların ve $\mathbb{Q}(i)$ cisminin neden tek bir yapının üç durumu olduğunu ve bu yapının $\mathbb{Z}/6$ için neden bozulduğunu bir arkadaşınıza açıklayın.
- Küçük proje: $-10$'dan $-1$'e kadar olan her $d$ tam sayısı için $\mathbb{Z}[\sqrt d]$ içinde normu en çok $30$ olan elemanları bulun ve iki farklı çarpanlara ayrılışı olan sayıları arayın.
