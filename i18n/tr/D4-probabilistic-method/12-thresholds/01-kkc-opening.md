---
title: "Bir özellik nerede ortaya çıkar"
source: content/D4-probabilistic-method/12-thresholds/01-kkc-opening.md
source_hash: "c880cea1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 4 birkaç çizge özelliğinin eşiğini buldu: bir üçgen $p = 1/n$ yakınında, bağlantılılık $p = \ln n / n$ yakınında ortaya çıkar. Her ispat, kendi özelliğinin yapısını kullandı. Bu bölüm genel bir soru sorar. Artan bir özellik verildiğinde, onun eşiği, sayımların beklenen değerlerinin verdiği en basit sınırdan ne kadar uzak olabilir? 2022'de bulunan yanıt, aynı anda bütün artan özellikler için, en çok bir logaritmik çarpandır.

## Sonlu bir kümenin yukarı kümeleri

$X$, $N \ge 1$ noktalı sonlu bir küme ve $0 \le p \le 1$ olsun. $X_p$, $X$'in her noktasını, birbirinden bağımsız olarak, $p$ olasılıkla içeren rastgele alt kümesi olsun. Dağılımı, bütün $p_i = p$ olmak üzere, Bölüm 8'in $\mu_p$ çarpım ölçüsüdür (@eq:corr-product): bir $S \subseteq X$ kümesi için $\mu_p(S) = p^{|S|} (1 - p)^{N - |S|}$'dir. $X$'in alt kümelerinden oluşan bir $\mathcal{F}$ ailesi için $\mu_p(\mathcal{F}) = \mathbb{P}(X_p \in \mathcal{F})$ yazarız.

Bu bölümde aile bir yukarı kümedir (@def:corr-up-set): $\mathcal{F}$'nin bir üyesini içeren bir küme de üyedir. Boş olmayan ve boş kümeyi üye olarak içermeyen yukarı küme *aşikâr değildir*. $\emptyset$'yi içeren bir yukarı küme her kümeyi içerdiğinden, aşikâr olmayan bir yukarı küme ne boştur ne de $\mathcal{P}(X)$'in tamamıdır. *Minimal elemanları*, başka hiçbir üyeyi içermeyen üyeleridir. Her üye bir minimal eleman içerir, dolayısıyla yukarı küme, bir minimal eleman içeren kümelerin ailesidir. Minimal elemanların ailesi için $\mathcal{H}$, bir minimal elemanın en büyük büyüklüğü için de
$$ \ell(\mathcal{F}) = \max \{ |S| : S \in \mathcal{H} \} $$ {#eq:kkc-ell}
yazarız. Aşikâr olmayan bir yukarı küme için $\ell(\mathcal{F}) \ge 1$'dir.

Bir çizge özelliği bu türden bir yukarı kümedir. $X$ olarak $[n]$'nin $\binom{n}{2}$ ikilisinin kümesini alın; o zaman $X_p$, $G(n, p)$'nin ayrıt kümesidir (@def:gnp-model). Çift sayı olan $n$ için mükemmel eşlemesi olan çizgeler bir yukarı küme oluşturur. Minimal elemanları, $K_n$'nin, her birinde $n/2$ ayrıt olan $(n - 1)(n - 3) \cdots 1$ mükemmel eşlemesidir, dolayısıyla $\ell = n/2$'dir. Hamilton döngüleri için minimal elemanlar $(n-1)!/2$ döngüdür ve $\ell = n$'dir. Bölümün başındaki soru, $[n]$'nin $\binom{n}{3}$ üçlüsünün $X$ kümesi üzerindedir ve $\ell = n/3$'tür.

## Kritik olasılık

$\mu_p(\mathcal{F})$ olasılığı $p$'nin bir polinomudur. $a_k$, büyüklüğü $k$ olan üyelerin sayısıysa
$$ \mu_p(\mathcal{F}) = \sum_{k=0}^{N} a_k \, p^k (1 - p)^{N - k} . $$ {#eq:kkc-mu-poly}
olur. Aşikâr olmayan bir yukarı küme için bu, $p = 0$'da $0$, $p = 1$'de $1$'dir. Ayrıca kesin artandır. İspat, @prop:gnp-monotone-coupling önermesindeki bağlaşımdır. Her $x$ noktasına, birbirinden bağımsız olarak, $[0, 1]$ içinde düzgün dağılımlı bir $U_x$ sayısı verin ve $X_p = \{ x : U_x \le p \}$ olsun. $p < p'$ için $X_p \subseteq X_{p'}$'dür, dolayısıyla $X_p \in \mathcal{F}$ ise $X_{p'} \in \mathcal{F}$ olur. Dahası, bir $S$ minimal elemanı sabitleyin. Pozitif olasılıkla her $U_x$, $p$'den büyüktür ve $x \in S$ olan $U_x$'ler en çok $p'$'dür. O zaman $X_p = \emptyset$, $\mathcal{F}$ içinde değildir ama $X_{p'} \supseteq S$, $\mathcal{F}$ içindedir; dolayısıyla $\mu_p(\mathcal{F}) < \mu_{p'}(\mathcal{F})$ olur. $0$'dan $1$'e giden sürekli ve kesin artan bir fonksiyon $1/2$ değerini bir kez alır.

::: definition def:kkc-critical (Kritik olasılık)
$\mathcal{F}$, sonlu bir $X$ kümesinin alt kümelerinden oluşan, aşikâr olmayan bir yukarı küme olsun. $\mu_p(\mathcal{F}) = 1/2$ olan tek $p \in (0, 1)$ sayısına **kritik olasılık** (critical probability) denir ve bu sayı $p_c(\mathcal{F})$ ile gösterilir.
:::

::: lean def:kkc-critical
:::

$1/2$ değeri bir uzlaşımdır. Bollobás ve Thomason teoremi (@thm:gnp-bollobas-thomason), aynı ispatla, her yukarı küme için geçerlidir: $k = \lfloor \omega \rfloor$ olmak üzere, $p \le p_c/\omega$ için $\mu_p(\mathcal{F}) \le (\ln 2)/k$ ve $\omega p_c \le p \le 1$ için $\mu_p(\mathcal{F}) \ge 1 - 2^{-k}$ olur. Dolayısıyla aşikâr olmayan yukarı kümelerden oluşan bir dizi için, örneğin her $n$ için bir artan çizge özelliği için, kritik olasılık @def:gnp-threshold anlamında bir eşik fonksiyonudur. Bir özelliğin nerede ortaya çıktığını sabit bir çarpan farkıyla bulmak, $p_c$'yi sabit bir çarpan farkıyla kestirmektir.

::: example ex:kkc-three-families (Üç küçük yukarı küme)
$\mathcal{F}_1$, $\{1, 2, 3, 4\}$'ün $\{1, 2\}$'yi içeren alt kümelerinin ailesi, $\mathcal{F}_2$ ise $\{1, 2, 3\}$ ile kesişen alt kümelerinin ailesi olsun. $\mathcal{F}_3$, $K_4$'ün ayrıtlarından oluşan ve bir mükemmel eşleme içeren kümelerin ailesi olsun. $K_4$'ün üç mükemmel eşlemesi, ayrıt kümeleri olarak ayrıktır; dolayısıyla “eşleme bulunur” olayları bağımsızdır. O zaman
$$ \mu_p(\mathcal{F}_1) = p^2 , \qquad \mu_p(\mathcal{F}_2) = 1 - (1 - p)^3 , \qquad \mu_p(\mathcal{F}_3) = 1 - (1 - p^2)^3 . $$
$\mu_p = 1/2$'yi çözmek $p_c(\mathcal{F}_1) = 1/\sqrt{2} \approx 0.7071$, $p_c(\mathcal{F}_2) = 1 - 2^{-1/3} \approx 0.2063$ ve $p_c(\mathcal{F}_3) = \sqrt{1 - 2^{-1/3}} \approx 0.4542$ verir. Burada $\ell(\mathcal{F}_1) = 2$, $\ell(\mathcal{F}_2) = 1$ ve $\ell(\mathcal{F}_3) = 2$'dir. @fig:kkc-mu-p üç eğriyi gösteriyor.
:::

::: figure fig:kkc-mu-p {fig=d4-kkc-mu-p width=1}
@ex:kkc-three-families örneğindeki üç yukarı küme için $\mu_p(\mathcal{F})$ olasılığı, $p$'ye göre. Her nokta, eğrinin $1/2$'yi geçtiği kritik olasılığı işaretler: $\mathcal{F}_2$ için $0.2063$, $\mathcal{F}_3$ için $0.4542$ ve $\mathcal{F}_1$ için $0.7071$.
:::

## $\mu_p$ ve $p_c$'yi hesaplama

Küçük bir taban kümesi için bir program @eq:kkc-mu-poly polinomunu kesin olarak bulabilir. Yukarı kümeyi, $X = \{0, \dots, N - 1\}$'in ikili tabanda sayı olarak yazılmış alt kümeleriyle indislenen $2^N$ bitlik bir dizi olarak saklar.

::: algorithm alg:kkc-mu-p (Minimal elemanlardan $\mu_p(\mathcal{F})$ polinomu)
1. minimal elemanları $2^N$ bitlik bir `up` dizisinde işaretleyin
2. her $i = 0, \dots, N - 1$ noktası ve $i$'yi içeren her $S$ kümesi için: $S \setminus \{i\}$ işaretliyse $S$'yi işaretleyin
3. her $k$ büyüklüğündeki işaretli kümeleri sayın; bu $a_0, \dots, a_N$'yi verir
4. $\sum_k a_k \, p^k (1 - p)^{N - k}$ toplamını döndürün
:::

$i$ noktası üzerindeki geçişten sonra bir $S$ kümesi, bir $U$ minimal elemanı içeriyorsa ve $S \setminus U$, $\{0, \dots, i\}$'nin içinde kalıyorsa işaretlidir. Dolayısıyla son geçişten sonra işaretli kümeler $\mathcal{F}$'nin üyeleridir. Geçişler $N \, 2^N$ adım alır.

```go file=examples/D4/thresholds/thresholds.go region=up-set
up := make([]bool, 1<<n)
for _, s := range sets {
    up[s] = true
}
for i := 0; i < n; i++ { // now up[s] holds when a member u lies inside s and s - u lies inside {0, ..., i}
    for s := 0; s < 1<<n; s++ {
        if s&(1<<i) != 0 && up[s^(1<<i)] {
            up[s] = true
        }
    }
}
```

O zaman kritik olasılık $\mu_p(\mathcal{F}) = 1/2$'nin köküdür. $\mu_p(\mathcal{F})$ arttığından ikiye bölme yöntemi onu bulur.

::: algorithm alg:kkc-critical ($p_c$ için ikiye bölme)
1. $lo = 0$ ve $hi = 1$ olsun; böylece $\mu_{lo} \le 1/2 < \mu_{hi}$'dir
2. $60$ kez tekrarlayın: $mid = (lo + hi)/2$ olsun; $\mu_{mid}(\mathcal{F}) \le 1/2$ ise $lo = mid$, değilse $hi = mid$ yapın
3. $lo$'yu döndürün
:::

Her adım $p_c$'yi $[lo, hi]$ içinde tutar ve aralığı yarıya indirir. $60$ adımdan sonra hata en çok $2^{-60}$'tır; bu, toplamın yuvarlama hatasının altındadır.

```go file=examples/D4/thresholds/thresholds.go region=bisect
lo, hi := 0.0, 1.0 // f(lo) <= 1/2 < f(hi)
for range 60 {
    mid := (lo + hi) / 2
    if f(mid) <= 0.5 {
        lo = mid
    } else {
        hi = mid
    }
}
return lo
```

Testler, @ex:kkc-three-families örneğindeki kapalı biçimleri kontrol eder ve diziyi, her kümenin doğrudan bir testiyle karşılaştırır. $50$ rastgele aile üzerinde, $\mu_p(\mathcal{F})$'nin adımı $0.01$ olan bir ızgara üzerinde arttığını kontrol eder.

::: check chk:kkc-opening
1. $\mathcal{F}$, $\{1, 2, 3, 4\}$'ün en az $3$ noktalı alt kümelerinin ailesi olsun. Minimal elemanlarını, $\ell(\mathcal{F})$'yi ve $\mu_p(\mathcal{F})$'yi bulun.
2. $p_c$'nin tanımı neden $\emptyset$ ve $\mathcal{P}(X)$ yukarı kümelerini dışlamak zorundadır?
3. $\mathcal{F}$, $X$'in tamamını içeren kümelerin ailesi olsun. $p_c(\mathcal{F})$ ve $\ell(\mathcal{F})$'yi bulun.
:::
