---
title: "Parçalanma biçimleri"
source: content/T2-algebraic-number-theory/04-ramification/09-ramk-shapes.md
source_hash: "4b811b68"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:ramk-opening kısmının ikinci deneyine geri dönüyoruz. Soru, hangi $p \equiv 1 \pmod 3$ asalları için $x^3 \equiv 2$'nin üç çözümü olduğuydu. Artık her biçimin ne sıklıkla ortaya çıktığını ve neden hiçbir denkliğin bunu belirlemediğini söyleyebiliriz.

## Bir sayım

$x^3 - 2$'nin diskriminantı $-108$'dir, dolayısıyla $2$ ve $3$ dışındaki her asal $L = \mathbb{Q}(\sqrt[3]{2}, \omega)$'da dallanmamıştır ve Frobenius sınıfı $S_3$'ün üç sınıfından biridir. @prop:ramk-cycles gereğince sınıf, $K = \mathbb{Q}(\sqrt[3]{2})$'deki biçimi belirler. $10\,000$'den küçük böyle $1227$ asal vardır ve @alg:ramk-frobenius bunları sayar.

| $K$'deki biçim | Frobenius sınıfı | 10 000'den küçük asallar | oran | sınıfın büyüklüğü bölü 6 |
| --- | --- | --- | --- | --- |
| tam parçalanır | birim eleman | 200 | 0.1630 | 0.1667 |
| normlar $p$ ve $p^2$ | 3 transpozisyon | 616 | 0.5020 | 0.5000 |
| atıl | uzunluğu 3 olan 2 devir | 411 | 0.3350 | 0.3333 |

Oranlar $\frac16$, $\frac12$ ve $\frac13$'e yakındır (@fig:ramk-shapes). A5'in @thm:cgal-chebotarev olarak ifade ettiği Chebotarev teoremi, bunların limitler olduğunu söyler. Grubun her elemanı eşit sıklıkta Frobenius elemanıdır. Teorem bu ciltte ifade edilir, ispatlanmaz. $\frac12$ oranı daha azını gerektirir. Bu, $p \equiv 2 \pmod 3$ olan asalların oranıdır ve bunlar, Dirichlet teoreminin güçlü biçimi gereğince bütün asalların yarısıdır.

::: figure fig:ramk-shapes {fig=t2-ramk-shapes width=0.9}
$X$, $10\,000$'e kadar olmak üzere, $5$'ten $X$'e kadar olan asallar arasında $\mathbb{Q}(\sqrt[3]{2})$'deki üç biçimin oranları. Kesikli çizgiler $\frac12$, $\frac13$ ve $\frac16$'dır. Sağda, her eğri için $p$'nin ayrılışı vardır; burada $\mathfrak{p}$ ve $\mathfrak{q}$'nun normları $p$ ve $p^2$'dir.
:::

## Hiçbir denklik belirleyici değildir

Kuadratik bir cisim için $p$'nin biçimi, Bölüm 8'in ispatladığı gibi, yalnızca $\lvert d_K \rvert$ modülünde $p$'ye bağlıdır. $K = \mathbb{Q}(\sqrt[3]{2})$ için böyle bir sayı yoktur.

::: proposition prop:ramk-no-congruence (Tam parçalanma, değişmeli olmayan bir cisimde bir denklik değildir) {lean="none: the proof uses the density theorem of Chebotarev, which Mathlib does not have"}
$K$ bir sayı cismi, $L$ onun $\mathbb{Q}$ üzerindeki Galois kapanışı olsun ve $\operatorname{Gal}(L/\mathbb{Q})$'nun değişmeli olmadığını varsayalım. O zaman her $m \geq 1$ için, $K$'de tam parçalanan sonsuz sayıda $p \equiv 1 \pmod m$ asalı ve $K$'de tam parçalanmayan sonsuz sayıda $p \equiv 1 \pmod m$ asalı vardır.
:::

::: proof
Chebotarev teoremini kullanıyoruz. $M = L(\zeta_m)$ olsun; bu, $\mathbb{Q}$'nun bir Galois genişlemesidir. $M$'de dallanmamış olan ve oradaki Frobenius elemanı $1$ olan bir asal $M$'de tam parçalanır. Demek ki $K$'de ve $\mathbb{Q}(\zeta_m)$'de tam parçalanır ve @thm:ramk-cyclotomic gereğince $m$ modülünde $1$'dir. Bu asallardan sonsuz sayıda vardır. Burada ve aşağıda $m$'yi bölen sonlu sayıda asalı dışarıda bırakıyoruz.

$L$ cismi $\mathbb{Q}(\zeta_m)$'nin içinde değildir, çünkü olsaydı $\operatorname{Gal}(L/\mathbb{Q})$ bir değişmeli grubun bir bölüm grubu olurdu. Demek ki $M \neq \mathbb{Q}(\zeta_m)$'dir ve $\operatorname{Gal}(M/\mathbb{Q}(\zeta_m))$'de bir $\sigma \neq 1$ vardır. Sonsuz sayıda $p$ asalının Frobenius sınıfında $\sigma$ vardır. $\sigma$'nın sınıfı $\operatorname{Gal}(M/\mathbb{Q}(\zeta_m))$ normal alt grubunun içindedir, dolayısıyla $p \equiv 1 \pmod m$ olur. $\sigma \neq 1$ ve $M = L(\zeta_m)$ olduğundan $\sigma$'nın $L$'ye kısıtlaması $1$ değildir. Demek ki $p$, $L$'de tam parçalanmaz ve @prop:ramk-split-subfield gereğince $K$'de tam parçalanmaz.
:::

Demek ki Kısım 1'deki $19$ ve $109$ çiftinin her modül için sonsuz sayıda benzeri vardır. Tam ifade şudur: $K$'de tam parçalanan asallar ancak ve ancak $K$'nin Galois kapanışı $\mathbb{Q}$ üzerinde değişmeli ise denkliklerle verilir. [@wyman1972] makalesi bunu birçok örnekle açıklar. Yönlerden biri @prop:ramk-no-congruence önermesidir. Öteki, her değişmeli cismi bir $\mathbb{Q}(\zeta_m)$'nin içine koyan Kronecker-Weber teoremini (A5, @thm:cycl-kronecker-weber) kullanır.

$\sqrt[3]{2}$ için bir kural vardır, ama başka tiptedir. Örneğin bir $p \equiv 1 \pmod 3$ asalı için $x^3 \equiv 2 \pmod p$'nin ancak ve ancak $a$ ve $b$ tam sayıları ile $p = a^2 + 27b^2$ ise üç çözümü vardır [@cox2013]. Demek ki $31 = 4 + 27$ ve $43 = 16 + 27$'nin üç çözümü vardır. Sınıf cismi teorisinde bu, tam sayıların yerine $\mathbb{Q}(\omega)$'nın idealleri için, yeniden bir denklik olur.

::: check chk:ramk-shapes
1. Galois kapanışının grubu $S_n$ olan, derecesi $n$ olan bir $K$ cisminde bir asal uzun vadede ne sıklıkla tam parçalanır?
2. $x^3 - 3x + 1$'in bir kökünün cismi $\mathbb{Q}$ üzerinde Galois'dır ve $d_K = 81$'dir. Dallanmamış asallar için hangi biçimler, hangi oranlarla ortaya çıkar?
3. $109$'u ve $127$'yi $a^2 + 27b^2$ biçiminde yazın.
:::
