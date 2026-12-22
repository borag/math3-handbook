---
title: Örüntüler
source: content/D2-combinatorics/03-permutation-statistics/06-pst-patterns.md
source_hash: "57c4d0b5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$41532$ permütasyonunun 2, 3 ve 4 yerlerinde, göreli sırası küçük, büyük, orta olan $1, 5, 3$ elemanları vardır. $41532$ permütasyonunun $132$ örüntüsünü içerdiğini söyleriz. Bu kısım, uzunluğu 3 olan bir örüntüden kaçınan permütasyonları sayar ve bir yığının sıralayabildiği permütasyonların $231$ örüntüsünden kaçınanlar olduğunu gösterir. Konuyu 1968'de Knuth'un yığınlar üzerine bir sorusu başlattı.

## İçerme ve kaçınma

::: definition def:pst-pattern (Örüntü)
$p \in S_k$ ve $w \in S_n$ olsun. Her $a, b \in [k]$ için ancak ve ancak $p_a < p_b$ ise $w_{i_a} < w_{i_b}$ olacak biçimde $i_1 < i_2 < \dots < i_k$ yerleri varsa $w$, $p$ örüntüsünü içerir. Aksi hâlde $w$, $p$ örüntüsünden **kaçınır** (avoids). $p$ örüntüsünden kaçınan $w \in S_n$ permütasyonlarının kümesini $\operatorname{Av}_n(p)$ ile gösteririz.
:::

::: lean def:pst-pattern
:::

Yani $w$'nin bazı $k$ elemanı, @ex:pst-records örneğindeki anlamda standartlaştırılınca $p$ oluyorsa $w$, $p$ örüntüsünü içerir. Her $w$, $1$ örüntüsünü içerir ve $w$, $21$ örüntüsünden ancak birim permütasyonsa kaçınır. `examples/D2/permstat` içindeki `Contains(w, p)` fonksiyonu içermeyi arama yaparak test eder.

$S_n$'nin üç dönüşümü örüntülere etki eder. $w_n \cdots w_1$ ters sırası, $(n + 1 - w_1) \cdots (n + 1 - w_n)$ tümleyeni ve $w^{-1}$ tersi, $w$ içindeki $p$ görünümlerini sırasıyla $p$'nin ters sırasının, tümleyeninin ya da tersinin görünümlerine götürür. Örneğin ters sıra sayesinde $|\operatorname{Av}_n(132)| = |\operatorname{Av}_n(231)|$ olur. Uzunluğu 3 olan altı örüntü, bu dönüşümler altında iki sınıfa ayrılır: $\{123, 321\}$ ve $\{132, 231, 213, 312\}$.

## Uzunluğu 3 olan örüntüler

::: theorem thm:pst-avoid-132 (132'den kaçınanlar) {lean="none: a Catalan decomposition of avoiders, long"}
Her $n \ge 0$ için $|\operatorname{Av}_n(132)| = C_n$, yani Catalan sayısıdır. Aynısı $231$, $213$ ve $312$ örüntüleri için de geçerlidir.
:::

::: proof
$n \ge 1$ olmak üzere $w \in \operatorname{Av}_n(132)$ olsun ve $n$, $k$ yerinde dursun. $w = L \, n \, R$ yazın; burada $L$'nin uzunluğu $k - 1$, $R$'nin uzunluğu $n - k$'dır. $L$'nin bir $a$ elemanı, $R$'nin bir $b$ elemanından küçük olsaydı $a, n, b$ bir $132$ görünümü olurdu. Demek ki $L$'nin her elemanı $R$'nin her elemanından büyüktür: $L$, $n - k + 1, \dots, n - 1$ değerlerini, $R$ ise $1, \dots, n - k$ değerlerini kullanır. İkisi de $132$'den kaçınır.

Tersine, $L$ ve $R$, $132$'den kaçınsın; $L$, $n - k + 1, \dots, n - 1$ değerleri üzerinde, $R$ ise $1, \dots, n - k$ değerleri üzerinde olsun. $L \, n \, R$ içinde, yerlerin bu sırasıyla $a < b < c$ olan bir $a, c, b$ görünümü bulunduğunu varsayalım. $a < c$ olduğundan $a$ harfi $n$ değildir. $a$, $L$'de ise $b > a$ olduğundan $b$, $R$'de olamaz ve $b < c$ olduğundan $b \ne n$ olur. Demek ki $b$, $L$'dedir ve $a$ ile $b$ arasında duran $c$ de $L$'dedir. $a$, $R$'de ise üçü de $R$'dedir. İki durum da $L$ ve $R$ seçimiyle çelişir. Demek ki $w = L \, n \, R$, $132$'den kaçınır.

Böylece $132$'den kaçınan ve $n$'si $k$ yerinde olan permütasyonlar, uzunlukları $k - 1$ ve $n - k$ olan kaçınan ikililerine karşılık gelir ve şu eşitlik vardır:
$$ |\operatorname{Av}_n(132)| = \sum_{k=1}^{n} |\operatorname{Av}_{k-1}(132)| \; |\operatorname{Av}_{n-k}(132)| , $$
olur; burada $|\operatorname{Av}_0(132)| = 1$'dir. Bu, Catalan sayılarının @eq:gf-catalan-rule indirgeme bağıntısıdır ve başlangıcı da aynıdır, dolayısıyla $|\operatorname{Av}_n(132)| = C_n$ olur. Ters sıra, tümleyen ve ters permütasyon, $132$'yi sırasıyla $231$'e, $312$'ye ve $132$'ye götürür; $312$'nin ters sırası da $213$'tür.
:::

İspat, Bölüm 1'deki Dyck yollarıyla (@def:invol-dyck-path) bir eşleme verir. Boş permütasyonu boş yola, $w = L \, n \, R$ permütasyonunu da $U \, D(L) \, D \, D(R)$ yoluna gönderin; burada $D(L)$, $L$'nin standartlaştırmadan sonraki yoludur. Uzunluğu pozitif olan her Dyck yolu, eksene ilk dönüşünde tek bir biçimde $U P D Q$ olarak ayrılır, bu yüzden bu dönüşüm $\operatorname{Av}_n(132)$ kümesinden uzunluğu $2n$ olan Dyck yollarına bir eşlemedir.

$\{123, 321\}$ sınıfı da Catalan sayılarını verir, ama ispatı başka bir fikir ister. Simion ve Schmidt, $\operatorname{Av}_n(123)$ kümesinden $\operatorname{Av}_n(132)$ kümesine, soldan sağa minimumların, yani kendilerinden önceki bütün elemanlardan küçük olan elemanların değerlerini ve yerlerini koruyan bir eşleme buldu [@simion1985]. @exr:pst-simion-schmidt alıştırması bu eşlemeyi kurmanızı ister. Böylece uzunluğu 3 olan altı örüntünün her birinden $C_n$ permütasyon kaçınır. `TestPatterns` testi bunu $n \le 8$ için kontrol eder.

## Yığınla sıralamak

Bir [yığın]{.idx}, harfleri üst üste tutar. En üste bir harf koyabilir ve en üstteki harfi çıkarabiliriz. Bir yığınla sıralamak için $w$'yi soldan sağa okuyun. Her harf yığına konmadan önce, en üstte duran ve ondan küçük olan bütün harfleri çıktıya çıkarın. Sonunda kalan bütün harfleri çıkarın.

::: algorithm alg:pst-stack-sort (Yığınla sıralama)
1. girdi: bir $w = w_1 \cdots w_n$ permütasyonu
2. $i = 1, 2, \dots, n$ için:
3. | yığın boş değilken ve en üstteki harf $w_i$'den küçükken: en üstteki harfi çıktıya çıkarın
4. | $w_i$'yi yığına koyun
5. yığının bütün harflerini çıktıya çıkarın
:::

```go file=examples/D2/permstat/pattern.go region=stacksort
for _, x := range w {
    for len(stack) > 0 && stack[len(stack)-1] < x { // pop the smaller tops
        out = append(out, stack[len(stack)-1])
        stack = stack[:len(stack)-1]
    }
    stack = append(stack, x)
}
for len(stack) > 0 {
    out = append(out, stack[len(stack)-1])
    stack = stack[:len(stack)-1]
}
```

Yığındaki harfler her zaman yukarıdan aşağıya doğru artar, çünkü bir harf ancak en üstteki ondan küçük bütün harfler çıktıktan sonra konur. @fig:pst-stack-sort içindeki resim algoritmayı $231$ ve $312$ üzerinde çalıştırır.

::: figure fig:pst-stack-sort {fig=d2-pst-stack-sort width=1.0}
Bir yığından tek geçiş. Her resim solda çıktıyı, sonra yığını ve sağda henüz okunmamış harfleri gösterir. Üstte: $231$, $213$ verir; 1 çok geç gelir, renkli. Altta: $312$, $123$ verir.
:::

::: definition def:pst-stack-sortable (Yığınla sıralanabilir permütasyon)
@alg:pst-stack-sort algoritmasının çıktısı $1 2 \cdots n$ ise $w$ permütasyonuna **yığınla sıralanabilir** (stack-sortable) denir.
:::

::: lean def:pst-stack-sortable
:::

::: theorem thm:pst-stack-sortable (Knuth'un yığınlar teoremi) {lean="none: rests on the stack algorithm and on thm:pst-avoid-132"}
Bir permütasyon ancak ve ancak $231$ örüntüsünden kaçınıyorsa yığınla sıralanabilirdir. Dolayısıyla $[n]$ kümesinin $C_n$ permütasyonu yığınla sıralanabilirdir.
:::

::: proof
$w$, yerleri bu sırada olan ve $a < b < c$ koşulunu sağlayan $b, c, a$ elemanlarıyla $231$ örüntüsünü içersin. Çıktı ancak $a$, $b$'den önce çıkarsa sıralıdır. $c$ geldiğinde $a$ henüz gelmemiştir, dolayısıyla $b$ ya çoktan çıkmıştır ya da yığındadır. $b$ yığındaysa üstündeki harfler $b$'den küçüktür, bu yüzden $c$ önce onları, sonra $b$'yi çıkarır. Her iki durumda da $b$, $a$ gelmeden önce çıkar ve çıktı sıralı olmaz.

Çıktı sıralı olmasın. O zaman bir $b$, bir $a < b$ harfinden önce çıkar. $b$ çıkarken $a$ yığında olsaydı, yığının sırası gereğince $a$, $b$'nin üstünde olur ve önce çıkardı. $a$ çoktan çıkmış olsaydı $b$'den önce çıkardı. Demek ki $b$ çıkarken $a$ henüz gelmemiştir. O zaman $b$ en sonda çıkmaz, yani $c > b$ olan bir harfin gelişiyle çıkarılmıştır. $b, c, a$ elemanları bir $231$ görünümü oluşturur.

Sayım, $231$ için @thm:pst-avoid-132 teoreminden çıkar.
:::

Knuth bu soruyu 1968'de yığınlar ve kuyruklar için sordu [@knuth1968, Kısım 2.2.1]. `TestPatterns` testi teoremi $n \le 8$ için kontrol eder.

## Büyüme hızları

Uzunluğu 3 olan bir örüntü için kaçınanların sayısı $4^n$ gibi büyür, çünkü $C_n \le 4^n$'dir. Daha uzun örüntüler için kesin sayımlar nadirdir. Bóna, $1342$'den kaçınanları saydı; bunlar $8^n$ gibi büyür [@bona1997]. $1234$'ten kaçınanlar ise $9^n$ gibi büyür. $1324$ için bilinen bir formül yoktur. Stanley ve Wilf, her örüntüden kaçınanların sayısının en çok üstel olduğu sanısını ortaya attı; Marcus ve Tardos bunu 2004'te ispatladı.

::: theorem thm:pst-marcus-tardos (Marcus-Tardos teoremi) {lean="none: the Füredi-Hajnal argument, long"}
Her $p$ örüntüsü için, $|\operatorname{Av}_n(p)| \le c_p^{\,n}$ eşitsizliğini bütün $n$ değerleri için birden sağlayan bir $c_p$ sabiti vardır.
:::

Bunu ispatlamıyoruz. İspat, soruyu 0-1 matrisleri üzerine bir soruya çevirir: $p$'nin permütasyon matrisinden kaçınan bir matristeki 1'lerin sayısı en çok bir sabit çarpı $n$'dir [@marcus2004]. Bunu, her $c^n$'den hızlı büyüyen $|S_n| = n!$ ile karşılaştırın. Demek ki herhangi tek bir örüntüden kaçınanlar, $S_n$'nin sıfıra giden bir payıdır.

::: check chk:pst-patterns
1. $w = 41532$ permütasyonu $231$ örüntüsünü içerir mi? $123$ örüntüsünü içerir mi?
2. @alg:pst-stack-sort algoritmasını $w = 4213$ ve $w = 2341$ üzerinde çalıştırın. Hangisi yığınla sıralanabilirdir?
:::
