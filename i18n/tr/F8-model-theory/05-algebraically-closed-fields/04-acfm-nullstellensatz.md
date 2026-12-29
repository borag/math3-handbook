---
title: "Nullstellensatz"
source: content/F8-model-theory/05-algebraically-closed-fields/04-acfm-nullstellensatz.md
source_hash: "81543610"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hilbert Nullstellensatz'ı, cebirsel kapalı bir cisim üzerindeki bir polinom denklemleri sisteminin, cebir bunu yasaklamadıkça bir çözümü olduğunu söyler. A7 bunu değişmeli cebirle ispatlar (@thm:nlst-weak ve @thm:nlst-strong). Burada model tamlıkla ikinci bir ispat veriyoruz. Bu ispatın gerektirdiği cebir, Hilbert taban teoremi ile maksimal ideallerin ve cebirsel kapanışların varlığıdır.

$K[x] = K[x_1, \dots, x_n]$'nin bir $I$ ideali için $Z(I) = \{ a \in K^n : f(a) = 0 \text{, her } f \in I \text{ için} \}$ onun sıfırlarının kümesi olsun.

::: theorem thm:acfm-nullstellensatz (Nullstellensatz)
$K$ cebirsel kapalı bir cisim, $I$ da $K[x_1, \dots, x_n]$'nin bir ideali olsun.

1. $I \neq K[x]$ ise $Z(I)$ boş değildir.
2. $f \in K[x]$, $Z(I)$'nın her noktasında $0$ ise bir $m \geq 1$ için $f^m \in I$ olur.
:::

1\. maddenin düşüncesi @fig:acfm-nullstellensatz içindedir. Bir maksimal ideale göre bölüm halkası, değişkenlerin sınıflarının bir sıfır oluşturduğu bir cisimdir. Bu cisim cebirsel kapalı bir $L$ cisminin içindedir ve model tamlık sıfırı $K$'ye indirir.

::: figure fig:acfm-nullstellensatz {fig=f8-acfm-nullstellensatz width=0.95}
1\. maddenin ispatı. $K$ cismi $K[x] / \mathfrak{m}$'nin, o da bir $L$ cebirsel kapanışının içindedir. Değişkenlerin sınıflarından oluşan $\xi$ noktası, $I$'nın $L^n$ içindeki bir sıfırıdır. “Ortak bir sıfır vardır” cümlesinin parametreleri $K$ içindedir ve bu cümle $L$'den $K$'ye iner. Resim, ispatın bu aşamasında $K$'den büyük olabilen $L$'nin büyüklüğünü göstermez.
:::

::: proof
1. @prop:rquo-maximal-exists gereğince $I$, bir $\mathfrak{m}$ maksimal idealinin içindedir. @thm:rquo-prime-maximal gereğince $L_0 = K[x] / \mathfrak{m}$ bir cisimdir. $K$'den $L_0$'a $a \mapsto a + \mathfrak{m}$ dönüşümü bir halka homomorfizmasıdır ve çekirdeği, $K$ cisminin $1$'i içermeyen bir idealidir, dolayısıyla $0$'dır. $K$'yi görüntüsüyle özdeşleştiririz. $L$, $L_0$'ın bir cebirsel kapanışı olsun (@thm:aclo-existence). O zaman $K \subseteq L$ cebirsel kapalı cisimlerdir, dolayısıyla @cor:acfm-complete gereğince $K \preccurlyeq L$ olur.

@cor:noeth-polynomials gereğince bazı $f_i$ polinomları için $I = (f_1, \dots, f_r)$'dir. $\xi = (x_1 + \mathfrak{m}, \dots, x_n + \mathfrak{m}) \in L^n$ olsun. $K[x] \to L_0$ dönüşümü, $K$'nin her elemanını sabit bırakan bir halka homomorfizmasıdır, dolayısıyla $f_i \in \mathfrak{m}$ olduğundan $f_i(\xi) = f_i + \mathfrak{m} = 0$'dır. Demek ki $L$ şunu sağlar:
$$ \exists x_1 \cdots \exists x_n \, (f_1(x) = 0 \wedge \dots \wedge f_r(x) = 0) , $$
bu, parametreleri $f_i$'lerin $K$ içindeki katsayıları olan bir formüldür. $K \preccurlyeq L$ olduğundan bu formül $K$ içinde de geçerlidir. $f_i$'lerin ortak bir $a \in K^n$ sıfırı, $I$'nın her $\sum_i h_i f_i$ elemanının bir sıfırıdır.

2. $f = 0$ ise $m = 1$ alın. $f \neq 0$ olsun. $K[x, t]$ içinde $J$, $f_1, \dots, f_r$ ve $1 - t f$ tarafından üretilen ideal olsun. Bunun $K^{n + 1}$ içinde sıfırı yoktur: bütün $f_i(a) = 0$ olan bir $(a, s)$ noktasında $f(a) = 0$, dolayısıyla $1 - s f(a) = 1$ olur. $n + 1$ değişkenle 1. madde gereğince $J = K[x, t]$'dir, dolayısıyla
$$ 1 = g_1 f_1 + \dots + g_r f_r + g_0 \, (1 - t f) \quad \text{öyle ki } g_i \in K[x, t] . $$
$K(x)$ rasyonel fonksiyonlar cisminde $t = 1 / f$ koyun. Bu, $K[x]$'in her elemanını sabit bırakan bir $K[x, t] \to K(x)$ halka homomorfizmasıdır ve $1 - tf$'yi $0$'a gönderir. $m \geq 1$ sayısını, her $g_i$'nin $t$'ye göre derecesinden büyük ya da ona eşit alın. O zaman $f^m g_i(x, 1/f)$ bir $h_i \in K[x]$ polinomudur ve $f^m = h_1 f_1 + \dots + h_r f_r$ olur. Bu $K(x)$ içinde geçerlidir, dolayısıyla $K[x]$ alt halkasında da geçerlidir ve $f^m \in I$ olur.
:::

Yeni $t$ değişkenini kullanan adım, Rabinowitsch hilesidir. A7 bunu herhangi bir cisim için @lem:nlst-rabinowitsch olarak ifade eder.

1\. maddenin ispatı, $L_0$'ın $K$ üzerinde cebirsel olduğunu göstermez. Bu, A7'nin gerek duyduğu Zariski lemmasıdır. Burada $\xi$ sıfırının nerede olduğunu bilmemiz gerekmez, çünkü model tamlık noktayı değil cümleyi taşır. Bunun bedeli Kısım 5.2'deki çalışmadır. $L_0 = K$ olduğu sonradan çıkar. $a \in K^n$, $\mathfrak{m}$'nin bir sıfırıysa $\mathfrak{m}$, $a$'da $0$ olan polinomların has idealinin içindedir. Demek ki ikisi eşittir ve her $x_i + \mathfrak{m}$ sınıfı $a_i + \mathfrak{m}$'dir.

::: example ex:acfm-nullstellensatz (Teoremin gerektirdiği iki varsayım)
1. $\mathbb{R}[x]$ içinde $(x^2 + 1)$ ideali maksimaldir ve $\mathbb{R}$ içinde sıfırı yoktur. $L_0$ cismi $\mathbb{C}$'nin bir kopyasıdır ve orada $x$'in sınıfı bir sıfırdır. Bozulan adım $\mathbb{R} \preccurlyeq \mathbb{C}$'dir: $\exists x \, (x^2 + 1 = 0)$ cümlesi ikisini ayırır.
2. $K[x]$ içinde $I = (x^2)$ ve $f = x$ olsun. O zaman $Z(I) = \{0\}$'dır ve $f$ orada $0$'dır. Ama $f \notin I$ ve $f^2 \in I$'dır. Demek ki 2. maddede bir kuvvet gereklidir.
:::

$Z(I)$ kümeleri A7'deki Zariski topolojisinin kapalı kümeleridir ve $f^m \in I \Rightarrow f \in I$ koşulunu sağlayan idealler radikal ideallerdir. Bu sözcüklerle 2. madde, $I \mapsto Z(I)$'nın radikal ideallerden kapalı kümelere birebir ve örten bir dönüşüm olduğunu söyler. Bu sözcükleri bir daha kullanmayacağız, ama Kısım 5.9, 2. maddenin kendisini kullanır.

::: check chk:acfm-nullstellensatz
1. 1\. maddenin ispatı $K$'nin cebirsel kapalı olduğunu nerede kullanır? $L$'nin cebirsel kapalı olduğunu nerede kullanır?
2. $K[x, y]$ içinde $I = (x^2, y^2)$ ve $f = x + y$ olsun. $f^m \in I$ olan en küçük $m$'yi bulun. Cevap $K$'nin karakteristiğine bağlı mıdır?
3. 1\. maddeyi kullanarak $\mathbb{C}[x, y]$'nin her maksimal idealinin, bir $(a, b)$ noktasında $0$ olan polinomların ideali olduğunu gösterin.
:::
