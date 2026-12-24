---
title: Sıçramalar
source: content/D7-extremal-combinatorics/02-erdos-stone-simonovits/08-esst-jumps.md
source_hash: "6b8a999c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:esst-chromatic gereğince bir çizgenin Turán yoğunluğu $0, \frac{1}{2}, \frac{2}{3}, \frac{3}{4}, \dots$ sayılarından biridir. Hiçbir çizgenin Turán yoğunluğu $0$ ile $\frac{1}{2}$ arasındaki açık aralıkta değildir. Hiperçizgeler için de böyle bir boşluk var mıdır?

::: corollary cor:esst-jump (İlk boşluk)
$k \ge 2$ olsun ve $\mathcal{H}$, en az bir ayrıtı olan $k$-düzgün bir hiperçizge olsun. O zaman ya $\pi(\mathcal{H}) = 0$ ya da $\pi(\mathcal{H}) \ge \frac{k!}{k^k}$ olur. Birinci durum, ancak ve ancak $\mathcal{H}$ $k$-parçalı ise geçerlidir.
:::

::: proof
$\mathcal{H}$ $k$-parçalı ise @cor:esst-partite-zero gereğince $\pi(\mathcal{H}) = 0$ olur. Değilse hiçbir [[complete-partite-hypergraph|tam k-parçalı hiperçizge]] $\mathcal{H}$'yi içermez, çünkü $k$-parçalı bir hiperçizgenin içerdiği her hiperçizge $k$-parçalıdır. $K^{(k)}(a)$ hiperçizgesinin $n = ka$ köşesi ve $a^k$ ayrıtı vardır, dolayısıyla şu elde edilir:
$$ \pi(\mathcal{H}) \ge \lim_{a \to \infty} \frac{a^k}{\binom{ka}{k}} = \frac{k!}{k^k} . $$
:::

$k = 2$ için bu sayı $\frac{1}{2}$'dir. $k = 3$ için $\frac{6}{27} = \frac{2}{9} \approx 0.222$, $k = 4$ için $\frac{24}{256} = \frac{3}{32}$ olur. $\frac{2}{9}$ sınırına ulaşılır: ayrıtları $123$, $124$, $345$ olan 3-düzgün hiperçizgenin Turán yoğunluğu, Frankl ve Füredi'nin ispatsız verdiğimiz bir teoremi gereğince $\frac{2}{9}$'dir [@franklfuredi1983].

## Seyrek hiperçizgelerin yoğun parçaları

Boşluğun daha güçlü bir biçimi vardır. Yoğunluğu küçük ve pozitif olan bir hiperçizge, bütününden çok daha yoğun olan büyük parçalar içerir. Erdős bunun hangi yoğunluklar için böyle olduğunu sordu.

::: definition def:esst-jump (Sıçrama)
$k \ge 2$ ve $0 \le \alpha < 1$ olsun. Aşağıdaki özelliği taşıyan bir $c > 0$ varsa $\alpha$ sayısına $k$ için bir **sıçrama** (jump) denir. Her $\varepsilon > 0$ ve her $m \ge k$ tam sayısı için bir $n_0$ vardır. $n \ge n_0$ köşeli $k$-düzgün bir hiperçizgenin yoğunluğu en az $\alpha + \varepsilon$ ise, bu hiperçizgenin, üzerindeki yoğunluğu en az $\alpha + c$ olan $m$ köşeli bir kümesi vardır.
:::

Önemli olan, $c$'nin $\varepsilon$'a da $m$'ye de bağlı olmamasıdır. Yoğunluğun $\alpha$'yı aşan kısmı istediğimiz kadar küçük olabilir, yine de sabit herhangi bir büyüklükteki bir alt küme sabit bir miktar kadar daha yoğundur.

::: proposition prop:esst-jump-zero ($k!/k^k$ sayısından küçük sayılar sıçramadır)
$k \ge 2$ olsun. $0 \le \alpha < \frac{k!}{k^k}$ koşulunu sağlayan her $\alpha$, $c = \frac{k!}{k^k} - \alpha$ ile $k$ için bir sıçramadır.
:::

::: proof
$\varepsilon > 0$ ve $m \ge k$ olsun. Yoğunluğu en az $\alpha + \varepsilon$ olan bir $\mathcal{G}$ hiperçizgesinin en az $\varepsilon \binom{n}{k}$ ayrıtı vardır ve bu sayı büyük $n$ için en az $\varepsilon n^k/(2 \, k!)$ olur. @cor:esst-partite-zero gereğince, $n$ sayısı $k$, $m$ ve $\varepsilon$ cinsinden büyük olduğunda $\mathcal{G}$, $K^{(k)}(m)$'yi içerir.

$b(m)$, $m$ köşeli $k$-parçalı bir hiperçizgenin en büyük ayrıt sayısı olsun. $k$-parçalı bir hiperçizge, bir köşesi çıkarıldığında $k$-parçalı kalır. Bu yüzden @prop:esst-density-exists için verilen ispat, $b(m)/\binom{m}{k}$ oranının $m$ ile artmadığını gösterir. $m = ka$ için bu oran, sınıf büyüklüklerinin geometrik ortalaması ile aritmetik ortalaması arasındaki eşitsizlik gereğince $a^k/\binom{ka}{k}$ olur, dolayısıyla limiti $\frac{k!}{k^k}$'dir. Demek ki her $m$ için $b(m) \ge \frac{k!}{k^k} \binom{m}{k}$ olur. $m$ köşeli ve $b(m)$ ayrıtlı bir tam $k$-parçalı hiperçizgenin sınıflarının büyüklüğü en çok $m$'dir, bu yüzden $K^{(k)}(m)$ onu içerir. Bu hiperçizgenin $m$ köşesi, $\mathcal{G}$'nin yoğunluğu en az $\frac{k!}{k^k} = \alpha + c$ olan bir parçasını gerer.
:::

Bir sıçrama, Turán yoğunlukları için bir boşluk verir; bu, aileler için de geçerlidir.

::: proposition prop:esst-jump-gap (Bir sıçrama bir boşluk verir)
$\alpha$, $c$ sabitiyle $k$ için bir sıçrama olsun. O zaman her biri en az bir ayrıta sahip $k$-düzgün hiperçizgelerden oluşan, boş olmayan hiçbir $\mathcal{F}$ ailesi için $\alpha < \pi(\mathcal{F}) < \alpha + c$ olmaz.
:::

::: proof
$0 < \varepsilon < c$ olmak üzere $\pi(\mathcal{F}) = \alpha + \varepsilon$ olduğunu varsayalım. $m \ge k$ olsun ve $\mathcal{G}$, $n$ köşeli, $\operatorname{ex}(n, \mathcal{F})$ ayrıtlı ve $\mathcal{F}$ içermeyen bir hiperçizge olsun. @prop:esst-density-exists gereğince yoğunluğu en az $\pi(\mathcal{F}) = \alpha + \varepsilon$ olur. Büyük $n$ için, üzerindeki yoğunluğu en az $\alpha + c$ olan $m$ köşeli bir kümesi vardır. $\mathcal{G}$'nin bu küme üzerindeki parçası $\mathcal{F}$ içermez, dolayısıyla $\operatorname{ex}(m, \mathcal{F})/\binom{m}{k} \ge \alpha + c$ olur. Bu, her $m \ge k$ için geçerlidir, dolayısıyla $\pi(\mathcal{F}) \ge \alpha + c$ olur; bu bir çelişkidir.
:::

## Hangi sayılar sıçramadır?

Çizgeler için $[0, 1)$ aralığındaki her sayı bir sıçramadır. Bu, Erdős ve Stone'un teoreminden çıkar ve @exr:esst-graph-jumps içinde ele alınır. Erdős aynısının her $k \ge 3$ için geçerli olduğu sanısını ortaya attı. Bu yanlıştır. Üç sonucu ispatsız veriyoruz.

- Frankl ve Rödl, $k \ge 3$ ve her $l > 2k$ tam sayısı için $1 - \frac{1}{l^{k-1}}$ sayısının $k$ için bir sıçrama olmadığını ispatladı [@franklrodl1984]. $k = 3$ ve $l = 7$ için bu sayı $\frac{48}{49}$'dir.
- Baber ve Talbot, $k = 3$ için $[0.2299, 0.2316)$ aralığındaki her sayının ve $[0.2871, \frac{8}{27})$ aralığındaki her sayının bir sıçrama olduğunu ispatladı [@babertalbot2011]. Bunlar $\frac{2}{9}$'den büyük sıçramalardır. $0.2871$ sayısı, $K_4^{(3)}$'ten bir ayrıt çıkarılınca elde edilen hiperçizgenin Turán yoğunluğu için onların bulduğu üst sınırdır; bu yoğunluk @exr:esst-minus-edge gereğince en az $\frac{2}{7} \approx 0.2857$ olur.
- Füredi, Pikhurko ve Simonovits, ayrıtları $abc$, $ade$, $bde$, $cde$ olan hiperçizgenin Turán yoğunluğunun $\frac{4}{9}$ olduğunu ispatladı [@furedipikhurko2003].

$\frac{2}{9}$'nin $k = 3$ için bir sıçrama olup olmadığı çözülmemiştir. Sıçrama ise $\frac{2}{9}$'nin hemen üstünde ikinci bir boşluk vardır. @prop:esst-jump-zero, $\frac{2}{9}$'nin kendisi hakkında hiçbir şey söylemez.

Liu ve Mubayi'nin bir ön baskısı, $\frac{4}{9}$'ün $k = 3$ için bir sıçrama olmadığını iddia eder (arXiv 2605.13567, 13 Mayıs 2026) [@liumubayi2026]. Yazarların sanısı, bunun sıçrama olmayan en küçük sayı olduğudur. Ön baskı hakem denetiminden geçmemiştir ve onu hiçbir yerde kullanmıyoruz.

@fig:esst-densities bilinen değerleri iki doğru üzerine yerleştirir. $k = 2$ için resim tamdır. $k = 3$ için ispatlanmış dört değeri ve boş olduğu bilinen bir aralığı işaretliyoruz.

::: figure fig:esst-densities {fig=d7-esst-densities width=1}
Tek hiperçizgelerin $[0, 1]$ içindeki Turán yoğunlukları. Üstte, $k = 2$: $1 - \frac{1}{r}$ değerleri, $r = 12$'ye kadar hepsi. Altta, $k = 3$: ispatlanmış değerlerden dördü, $0$, $\frac{2}{9}$, $\frac{4}{9}$ ve $\frac{3}{4}$, ayrıca $\frac{5}{9}$'ten $0.5617$'ye uzanan ve $\pi(K_4^{(3)})$'ü içeren aralık. Boyalı kısımlar ilk boşluklardır: $0$ ile $\frac{1}{2}$ arası ve $0$ ile $\frac{2}{9}$ arası.
:::

::: pitfall pit:esst-gap-open (Boşluk $2/9$ sayısında biter ve ardından ne geldiği bilinmiyor)
$k = 3$ için ispatlanmış boşluk, $0$ ile $\frac{2}{9}$ arasındaki açık aralıktır. $\frac{2}{9}$ sayısı bir Turán yoğunluğudur.
:::

::: check chk:esst-jumps
1. $k = 5$ için ilk boşluk nedir?
2. 4-düzgün hiperçizgelerden oluşan bir ailenin Turán yoğunluğu $0.09$ olabilir mi? İspatlanmış sonuçlar $0.1$ hakkında ne söyler?
3. @def:esst-jump içinde $c$'nin $m$'ye bağlı olmasına izin verilirse ne bozulur?
:::
