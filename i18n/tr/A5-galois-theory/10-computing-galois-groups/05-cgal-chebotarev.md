---
title: Asalları saymak
source: content/A5-galois-theory/10-computing-galois-groups/05-cgal-chebotarev.md
source_hash: "e8030d64"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dedekind teoremi, hangi devir tiplerinin örüntü olarak ortaya çıkabileceğini söyler. Sıradaki teorem olan **Chebotarev yoğunluk teoremi** (Chebotarev's density theorem) ise her birinin ne sıklıkla ortaya çıktığını söyler. Bir $S$ asallar kümesinin *yoğunluğu*, $p \leq X$ asallarından $S$ içinde olanların oranının $X \to \infty$ iken limitidir (bu limit varsa).

::: theorem thm:cgal-chebotarev (Chebotarev yoğunluk teoremi) {lean="none: Chebotarev's density theorem is not in Mathlib, and its proof is beyond this volume"}
$f \in \mathbb{Z}[x]$, $\mathbb{Q}$ üzerindeki grubu $G$ olan monik ve ayrılabilir bir polinom olsun ve $C$, $G$'nin bir eşlenik sınıfı olsun. O zaman Frobenius sınıfı $C$ olan ve $p \nmid \Delta(f)$ koşulunu sağlayan asalların yoğunluğu $\lvert C\rvert / \lvert G\rvert$'dir.
:::

Teoremi ispatlamıyoruz. İspatı, sayı cisimlerinin zeta fonksiyonları ve $L$-fonksiyonları aracılığıyla karmaşık analizi kullanır ve bu cildin dışında kalır. Bölümün notları kaynakları verir.

Bir örüntü, Frobenius sınıfının yalnızca devir tipini görür ve bir devir tipi, $G$'nin birkaç sınıfını içerebilir. Bu sınıflar üzerinden toplamak daha kaba bir biçim verir. Bu biçim, Frobenius'un 1896'da ispatladığı teoremden zaten çıkar [@frobenius1896].

::: corollary cor:cgal-frobenius-density (Bir örüntünün yoğunluğu) {lean="none: the statement rests on Chebotarev's density theorem, which is not in Mathlib"}
@thm:cgal-chebotarev ile verilen durumda $\lambda$ bir devir tipi olsun. $p \nmid \Delta(f)$ koşulunu sağlayan ve örüntüsü $\lambda$ olan asalların yoğunluğu, $G$'nin elemanları içinde devir tipi $\lambda$ olanların oranına eşittir. Özellikle, $G$'de ortaya çıkan her devir tipi, sonsuz sayıda asal için bir örüntü olarak ortaya çıkar ve $f$, yoğunluğu $1/\lvert G\rvert$ olan bir asallar kümesinin her $p$ elemanı için $p$ modülünde doğrusal çarpanlara parçalanır.
:::

::: proof
Örüntüsü $\lambda$ olan asallar, @thm:cgal-dedekind gereğince, Frobenius sınıfı $G$'nin $\lambda$ tipindeki elemanlardan oluşan sınıflarından biri olan asallardır. Bunların yoğunluğu, $\lvert C\rvert / \lvert G\rvert$ değerlerinin toplamıdır. Yoğunluğu pozitif olan bir küme sonsuzdur. $1, 1, \dots, 1$ örüntüsü yalnızca birim elemana aittir.
:::

## x³ − 2 kübiği

$x^3 - 2$ için grup $S_3$'tür ve bir birim eleman, üç transpozisyon ve iki 3-devir içerir. Bu yüzden bu sonuç, $1\,1\,1$, $1\,2$ ve $3$ örüntülerini sırasıyla $1/6$, $1/2$ ve $1/3$ yoğunluklarıyla öngörür. 2 ve 3 asalları $\Delta = -108$'i böler ve sonraki 9998 asal arasında bu örüntülerin sayıları 1634, 5010 ve 3354'tür. @fig:cgal-chebotarev içindeki resim, daha fazla asal geldikçe üç oranı izler.

::: figure fig:cgal-chebotarev {fig=a5-cgal-chebotarev width=0.95}
$x^3 - 2$ için üç örüntünün, 2 ve 3 dışındaki ilk $n$ asal içindeki oranları. $n$, logaritmik ölçekte 9998'e kadar gider. Kesikli doğrular, @cor:cgal-frobenius-density sonucundaki $1/6$, $1/2$ ve $1/3$ yoğunluklarıdır.
:::

Burada teorem kısmen elle kontrol edilebilir. $p \equiv 2 \pmod 3$ ise 3, $p - 1$'i bölmez, bu yüzden $a \mapsto a^3$, $\mathbb{F}_p^\times$ üzerinde birebir örten bir dönüşümdür. O zaman 2'nin tek bir küpkökü vardır ve örüntü $1\,2$ olur. Bu asalların yoğunluğu, aritmetik dizilerdeki asallar için Dirichlet teoremi gereğince $1/2$'dir. $p \equiv 1 \pmod 3$ ise 2'nin $\mathbb{F}_p$ içindeki küpköklerinin sayısı 3 ya da 0'dır. $S_3$'ün bir birim elemanı ve iki 3-devri olduğundan, teorem bu iki duruma $1/6$ ve $1/3$ yoğunluklarını verir. 31 modülünde üç kök vardır; 7 ve 13 modülünde hiç kök yoktur.

## x⁵ − 4x + 2 beşinci dereceden polinomu

@ex:cgal-quintic-s5, $x^5 - 4x + 2$ polinomunun grubunun $S_5$ olduğunu gösterdi. $S_5$'in devir tiplerinin sınıf büyüklükleri @prop:alt-class-size önermesindeki gibidir. $\Delta$'yı yalnızca $p = 2$ ve $p = 13259$ böler, bu yüzden ilk 10000 asalın 9998'i sayılır.

| örüntü | $1^5$ | $1^3\,2$ | $1\,2^2$ | $1^2\,3$ | $2\,3$ | $1\,4$ | $5$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $S_5$'in elemanları | 1 | 10 | 15 | 20 | 20 | 30 | 24 |
| öngörülen, $9998 \cdot k / 120$ | 83 | 833 | 1250 | 1666 | 1666 | 2500 | 2000 |
| sayılan | 69 | 820 | 1261 | 1667 | 1692 | 2555 | 1934 |

Bölümün açılış resmi (@fig:cgal-opening), aynı karşılaştırmayı ilk 200 asal için gösterir. Oradaki uyum daha kabadır ama yedi oranın sırası şimdiden doğrudur.

Elde ispat yokken sayımlar, $G$ için bir tahmin olarak kullanılabilir. Tek permütasyon tiplerinin örüntüleri olan $1^3\,2$, $2\,3$ ve $1\,4$, $9998$ asalın $5067$'sini alır ve bu yarıya yakındır. $A_5$ içindeki bir grup için bunlar hiç ortaya çıkmazdı. 4. derecede beş geçişli grubun devir tiplerinin oranları farklıdır, bu yüzden uzun sayımlar bunlardan birine işaret eder. Paketin `Shares` fonksiyonu oranları verir ve @exr:cgal-guess-from-shares alıştırmasında tahminler `Group` fonksiyonunun sonuçlarıyla karşılaştırılır.

Bir tahmin ispat değildir. Daha büyük derecelerde farklı gruplar, her devir tipi için aynı oranlara sahip olabilir. Örneğin mertebesi 27 olan ve $e$ dışındaki her elemanın mertebesinin 3 olduğu iki grup vardır. Kendi üzerlerine soldan çarpmayla etki ettiklerinde ikisi de 27. dereceden, aynı oranlara sahip geçişli gruplardır. Ama Dedekind teoremi, gözlenen her örüntüyü, $G$'nin o tipi içerdiğinin ispatına dönüştürür. Yeterince çok tiple, @ex:cgal-quintic-s5 örneğindeki gibi bir lemma $G$'nin $S_n$'nin tamamı olduğunu ispatlar.

## Özel bir durum olarak Dirichlet teoremi

$f = \Phi_n$ alın. Grubu $(\mathbb{Z}/n\mathbb{Z})^\times$'dir (@thm:cycl-galois-group). Bu grup değişmelidir, bu yüzden her sınıf tek elemanlıdır. @thm:cgal-dedekind ispatına daha yakından bakıldığında, $\bar\Phi_n$'nin kökleri $\zeta$'nın kuvvetlerinin indirgemeleri olarak numaralandırılırsa, $q \nmid n$ olan bir $q$ asalının Frobenius sınıfının $\zeta \mapsto \zeta^q$ otomorfizması olduğu görülür. Bu, $q$'nun $n$ modülündeki sınıfına karşılık gelir. Böylece Chebotarev teoremi, $n$ ile aralarında asal olan her $a$ kalan sınıfına asallar içinde $1/\varphi(n)$ yoğunluğunu verir. Bu, aritmetik dizilerdeki asallar için Dirichlet teoreminin güçlü biçimidir. @prop:cycl-primes-1-mod-n, $a = 1$ durumunu yoğunluk olmadan ispatlamıştı.

::: check chk:cgal-chebotarev
1. $x^4 + 1$ polinomunu $p$ modülünde doğrusal çarpanlara parçalayan $p$ asallarının yoğunluğu nedir? Bu asallar hangileridir?
2. Grubu $A_3$ olan indirgenemez bir kübik için hangi örüntüler ortaya çıkar ve hangi yoğunluklarla?
3. İndirgenemez, dördüncü dereceden bir $f$ polinomunun 1000 asal üzerindeki örüntüleri arasında $1\,3$ ve $4$ var. $G$ ne olabilir?
:::
