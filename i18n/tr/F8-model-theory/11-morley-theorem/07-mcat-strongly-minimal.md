---
title: "Güçlü minimal bir formül"
source: content/F8-model-theory/11-morley-theorem/07-mcat-strongly-minimal.md
source_hash: "489ad335"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cebirsel kapalı bir cisimde cismin bütünü güçlü minimaldir ve onu bir aşkınlık tabanı belirler. Genel olarak güçlü minimal bir küme aramamız gerekir. Bu kısım, asal model üzerinde tanımlanan bir tane bulur. Asıl nokta, bir modeldeki minimal bir kümeden, bütün elemanter genişlemelerde minimal kalan güçlü minimal bir kümeye geçmektir.

## “Sonsuz sayıda” bir formüle dönüşür

Her $k$ için “$\varphi(x, y)$'nin en az $k$ tane $x$ çözümü vardır” ifadesi $y$ değişkeninde bir formüldür. “Sonsuz sayıda” ifadesi bunların sonsuz bir tümel evetlemesidir ve genel olarak bir formül değildir (@exr:mcat-finite-classes). Vaught çifti yoksa bir formüldür.

::: proposition prop:mcat-infinity (“Sonsuz sayıda” birinci mertebedendir)
$T$, sonsuz modelleri olan ve Vaught çifti olmayan tam bir teori ve $\varphi(x, y)$ bir $\mathcal{L}$-formülü olsun. O zaman şu özelliği taşıyan bir $n \in \mathbb{N}$ vardır: $T$'nin her $\mathfrak{M}$ modeli ve $M$ içindeki her $a$ sıralısı için, $\varphi(\mathfrak{M}, a)$'nın $n$'den çok elemanı varsa $\varphi(\mathfrak{M}, a)$ sonsuzdur.
:::

::: proof
Böyle bir $n$ olmadığını varsayalım. O zaman her $n$ için $T$'nin bir $\mathfrak{M}_n$ modeli ve onun içinde, $\varphi(\mathfrak{M}_n, a_n)$ sonlu olacak ve $n$'den çok elemanı olacak biçimde bir $a_n$ sıralısı vardır. Kompaktlık teoremiyle bir Vaught çifti kurarız.

*Yeni semboller.* Tekli bir $P$ yüklemi ve $y$ için bir $c$ sabitler sıralısı.

*Cümleler.* @thm:mcat-two-cardinal ispatının 1. adımındaki gibi, $\Sigma$, $T$'yi ve şu olgular için cümleleri içersin. $P$ kümesi bir elemanter alt yapının evrenidir ve $c$'nin bileşenlerini içerir. En az bir eleman $P$ içinde değildir. $\varphi(x, c)$'nin her çözümünün bileşenleri $P$ içindedir. Her $k \in \mathbb{N}$ için $\varphi(x, c)$ formülünün en az $k$ çözümü vardır.

*Sonlu bir parça.* Bir $n$ için, yalnızca $k \leq n$ iken en az $k$ çözümden söz eder. $T$'nin sonlu modeli olmadığından $\mathfrak{M}_n$ modeli sonsuzdur. Demek ki yeni bir elemanı olan bir $\mathfrak{N}_n$ elemanter genişlemesi vardır. $\varphi(\mathfrak{M}_n, a_n)$ kümesi sonludur, dolayısıyla $\varphi(\mathfrak{N}_n, a_n)$'nin eleman sayısı aynıdır ve bu aynı kümedir. Dolayısıyla $P = M_n$ ve $c = a_n$ ile $\mathfrak{N}_n$ sonlu parçayı sağlar.

*Sonuç.* Kompaktlık gereğince $\Sigma$'nın bir modeli vardır. Bu model, $T$'nin $M \neq N$ olan $\mathfrak{M} \preccurlyeq \mathfrak{N}$ modellerinden ve $M$ içinde, $\varphi(\mathfrak{M}, c) = \varphi(\mathfrak{N}, c)$ sonsuz olan bir $c$ sıralısından oluşur. Bu bir Vaught çiftidir.
:::

Demek ki önermenin varsayımı altında “$\varphi(x, a)$'nın sonsuz sayıda çözümü vardır”, “$\varphi(x, a)$'nın en az $n + 1$ çözümü vardır” demektir ve bu, $a$ hakkında, $T$'nin bütün modellerinde aynı olan bir $\mathcal{L}$-formülüdür.

::: proposition prop:mcat-minimal-formula (Asal model üzerinde güçlü minimal bir formül)
$T$, sayılabilir bir dilde Vaught çifti olmayan ω-kararlı bir teori olsun. O zaman $T$'nin bir $\mathfrak{M}_0$ asal modeli ve $M_0$ içindeki $a$ parametreleriyle, tek bir $x$ değişkeninde güçlü minimal bir $\varphi(x, a)$ formülü vardır.
:::

::: proof
$A = \emptyset$ ile @thm:mcat-prime-over gereğince bir $\mathfrak{M}_0$ asal modeli vardır. Sonsuzdur.

*Minimal bir formül.* $x = x$ $\mathcal{L}(M_0)$-formülünün $\mathfrak{M}_0$ içinde sonsuz sayıda çözümü vardır. $x$ değişkenindeki, $\mathfrak{M}_0$ içinde sonsuz sayıda çözümü olan bütün $\mathcal{L}(M_0)$-formüllerinin en küçük rankı $\alpha$ olsun; rankı $\alpha$ olanların arasından derecesi en küçük olan bir $\varphi(x, a)$ seçin. $\psi(x)$ bir $\mathcal{L}(M_0)$-formülü olsun ve $\varphi \wedge \psi$ ile $\varphi \wedge \neg \psi$'nin ikisinin de $\mathfrak{M}_0$ içinde sonsuz sayıda çözümü olduğunu varsayalım. $\varphi$'nin seçimi gereğince ikisinin de rankı $\alpha$'dır ve her birinin derecesi en az $\varphi$'nin derecesi kadardır. Ama bu iki derecenin toplamı en çok $\varphi$'nin derecesidir. Bu bir çelişkidir. Demek ki $\varphi(\mathfrak{M}_0, a)$, $\mathfrak{M}_0$ içinde minimaldir.

*Güçlü minimaldir.* Bir $\mathfrak{N} \succcurlyeq \mathfrak{M}_0$ içinde, $\varphi(x, a) \wedge \psi(x, b)$ ile $\varphi(x, a) \wedge \neg \psi(x, b)$'nin ikisinin de $\mathfrak{N}$ içinde sonsuz sayıda çözümü olacak biçimde bir $\psi(x, z)$ $\mathcal{L}$-formülü ve $N$ içinde bir $b$ sıralısı olduğunu varsayalım. $\varphi(x, y) \wedge \psi(x, z)$ ve $\varphi(x, y) \wedge \neg \psi(x, z)$ formülleri için @prop:mcat-infinity gereğince, $T$'nin bütün modellerinde $n$'den çok çözümün sonsuz sayıda çözüm demek olduğu ortak bir $n$ vardır. $\mathfrak{N}$ modeli şunu sağlar:
$$ \exists z \; \bigl( \text{şu ikisinin her biri için, } \varphi(x, a) \wedge \psi(x, z) \text{ ve } \varphi(x, a) \wedge \neg \psi(x, z) \text{, çözüm sayısı şundan büyüktür: } n \text{; değişken } x \bigr) . $$
Bu bir $\mathcal{L}(M_0)$-cümlesidir, dolayısıyla $\mathfrak{M}_0$ içinde, $z$ için $M_0$'daki bir $b_0$ ile doğrudur. O zaman iki formülün de $\mathfrak{M}_0$ içinde sonsuz sayıda çözümü vardır. Bu, $\varphi(x, a)$'nın $\mathfrak{M}_0$ içinde minimal olmasıyla çelişir.
:::

İki varsayım da kullanılır. Rank minimal kümeyi verir, $n$ sınırı da bir ayrılmayı $\mathfrak{N}$'den $\mathfrak{M}_0$'a taşır. @ex:morr-minimal-not-strongly örneğinde bir modelin minimal bir kümesi güçlü minimal değildir.

## Doğrularından büyük iki model

::: example ex:mcat-group-four (İkinci mertebeden elemanları üzerinde bir grup)
Gruplar dilinde $G = (\mathbb{Z}/4)^{(\omega)}$ ve $T = \operatorname{Th}(G)$ olsun. @ex:morr-components örneğindeki akıl yürütmenin birinci kısmı yalnızca bütün $x$'ler için $4x = 0$ olduğunu ve yalnızca $x \in 2N$ için $2x = 0$ olduğunu kullanır. Demek ki $T$'nin her $\mathfrak{N}$ modelinin $\mathbb{Z}/4$ üzerinde bir modül olarak bir tabanı vardır. Taban sonsuzdur ve büyüklüğü $N$'ninkidir. Dolayısıyla $T$ her sonsuz $\kappa$ için $\kappa$-kategoriktir.

*Güçlü minimal küme.* Aynı örnek gereğince $G_2 = \{x : 2x = 0\}$ güçlü minimaldir ve $\emptyset$ üzerinde tanımlanır; grubun bütününün rankı ise $2$'dir. Demek ki $\mathfrak{N}$, $N_2 = 2N$ güçlü minimal kümesinden çok daha büyüktür.

*$N_2$'den $N$'ye dönüş.* $x \in N \setminus N_2$ ve $b = 2x \in N_2$ olsun. $2x = b$ formülü $x$'in $N_2$ üzerindeki tipini yalıtır. Bunu görmek için $2x' = b$ de olsun; o zaman $g \in 2N$ olmak üzere $x' = x + g$ olur. $x$ elemanı $N$'nin bir tabanına aittir. Yerine $x'$'nü koyarsak yine bir taban elde ederiz. $x$'i $x'$'ne götüren ve öbür taban elemanlarını sabit bırakan doğrusal dönüşüm bir otomorfizmadır ve $2N$'nin her elemanını sabit bırakır. Demek ki $x$ ile $x'$'nün $N_2$ üzerindeki tipleri aynıdır. $N_2$ vektör uzayının $\mathbb{F}_2$ üzerindeki bir $B$ tabanı için, her $b \in B$ için $2x_b = b$ olan bir $x_b$ seçin. Bu elemanlar $N$'nin bir tabanıdır, çünkü ikiyle çarpma bir $N / 2N \cong 2N = N_2$ izomorfizması verir. Demek ki $N$'yi $N_2$'nin boyutu belirler. @fig:mcat-strongly-minimal bunu iki taban elemanı için gösterir.
:::

::: figure fig:mcat-strongly-minimal {fig=f8-mcat-strongly-minimal width=0.95}
$(\mathbb{Z}/4)^2$'nin on altı elemanı, $2b = 0$ olan $b$ elemanlarının alt grubu üzerinde. $(r, s)$ ikilisi $rs$ olarak yazılmıştır. Her $b$'nin üstünde $2x = b$'nin dört çözümü durur. $00$ üzerindeki çözümler alt grubun kendisidir. @ex:mcat-group-four örneğinin grubunda alt grup ve her sütun sonsuzdur ve resim öbür bütün elemanları dışarıda bırakır.
:::

::: example ex:mcat-projective-plane (Düzlemi doğru belirler)
$K$ cebirsel kapalı bir cisim olsun. $\mathfrak{P}$, bir yapı olarak $K$ üzerindeki projektif düzlem olsun. Elemanları noktalar ve doğrulardır. Bağıntılar “bir noktadır”, “bir doğrudur” ve “$p$ noktası $h$ doğrusunun üzerindedir” bağıntılarıdır. Bir $\ell$ doğrusunu sabit tutalım ve $D$, onun noktalarının kümesi olsun.

*$D$ güçlü minimaldir.* Bir noktayı ya da bir doğruyu, $K^3$ içinde, bir çarpan farkıyla, bir üçlü verir. Sıfırdan farklı ilk koordinatı $1$ yaparız ve dördüncü bir koordinat olarak noktalar için $0$, doğrular için $1$ ekleriz. Böylece noktalar ve doğrular $K^4$'ün tanımlanabilir alt kümeleri olur ve “üzerinde bulunma” tanımlanabilir bir bağıntıdır. $\ell$'nin noktaları $K$ ve bir nokta daha olur. Demek ki $\mathfrak{P}$ içinde tanımlanabilir her küme $K$ içinde tanımlanabilirdir ve $D$'nin tanımlanabilir bir alt kümesi sonludur ya da sonlu tümleyenlidir. Şimdi bir $\psi(x, y)$ formülünü sabit tutalım. $K$ cismi için @prop:morr-sm-tests önermesinin 3. maddesi gereğince, her $b$ için $D$'nin en çok $k$ noktası $\psi(x, b)$'yi sağlayacak ya da en çok $k$ noktası $\neg \psi(x, b)$'yi sağlayacak biçimde bir $k$ vardır. Bu, $\ell$ parametresiyle, $\mathfrak{P}$ içinde doğru olan bir cümledir. Demek ki her elemanter genişlemede doğrudur ve aynı test gereğince $D$ güçlü minimaldir.

*Her nokta $D$'den gelir.* $q_1 \neq q_2$, $\ell$ üzerinde olmayan noktalar olsun. $p$, $q_1 q_2$ doğrusunun üzerinde olmayan bir nokta olsun. $q_1 p$ ve $q_2 p$ doğruları $\ell$ ile $u_1$ ve $u_2$ noktalarında kesişir. O zaman $p$, $q_1 u_1$ ve $q_2 u_2$ doğrularının tek ortak noktasıdır. Demek ki $p$, $\{q_1, q_2, \ell, u_1, u_2\}$ üzerinde tanımlanabilirdir. $q_1 q_2$ üzerindeki noktalar için $q_1$'in ya da $q_2$'nin yerine, bu doğrunun ve $\ell$'nin dışında bir $q_3$ noktası kullanın; $q_3$ noktasının kendisi yukarıdaki $p$ noktalarından biridir. Bir doğru, noktalarından ikisiyle tanımlanabilir. Demek ki $\mathfrak{P}$'nin tamamı $\operatorname{dcl}(D \cup \{\ell, q_1, q_2\})$ içindedir. Düzlemin boyutu birden büyüktür, ama üç parametre ve bir doğrunun noktaları onun tamamını tanımlar.
:::

İki örnekte de model güçlü minimal kümesinden büyüktür ve modelin her elemanı o kümeye bir formülle bağlıdır. Sıradaki kısım bunun genel olarak böyle olduğunu ispatlar.

::: check chk:mcat-strongly-minimal

1. $T$, $\mathbb{Q}$ üzerindeki sonsuz vektör uzaylarının teorisi ve $\varphi(x, y)$, $x = y \vee x = 2y$ olsun. @prop:mcat-infinity önermesindeki en küçük $n$'yi bulun.
2. @prop:mcat-minimal-formula ispatı $T$'nin ω-kararlı olduğunu nerede, Vaught çifti olmadığını nerede kullanır?
3. @fig:mcat-strongly-minimal içinde hangi $x$ elemanları $2x = 20$'yi sağlar?
:::
