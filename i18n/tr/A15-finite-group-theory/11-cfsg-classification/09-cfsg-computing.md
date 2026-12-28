---
title: Hesaplama
source: content/A15-finite-group-theory/11-cfsg-classification/09-cfsg-computing.md
source_hash: "09af5472"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayarın basit bir permütasyon grubunu ve mertebesini bulduğunu varsayın. Grup nedir? Sınıflandırmayla bu, bir listede aramadır. Mertebelerin çoğu için yalnızca bir cevap vardır.

## Bir basit grubun mertebesi

::: theorem thm:cfsg-orders (Mertebeleri aynı olan basit gruplar) {lean="none: stated without proof, it needs the classification"}
$S$ ve $T$, $|S| = |T|$ olan ve izomorf olmayan, değişmeli olmayan sonlu basit gruplar olsun. O zaman sınıflandırma gereğince $S$ ve $T$, uygun bir sırayla, şunlardır:

1. $A_8$ ve $\mathrm{PSL}_3(4)$, ya da
2. bir $m \ge 3$ ve tek sayı olan bir $q$ için $\mathrm{P}\Omega_{2m+1}(q)$ ve $\mathrm{PSp}_{2m}(q)$.

Bu çiftlerin her biri, mertebeleri aynı olan ve izomorf olmayan iki gruptan oluşur.
:::

*Bu burada ispatlanmaz*; bkz. [@kimmerle1990]. Sınıflandırmayla bu, @thm:liet-table içindeki formüller hakkında bir ifadedir. Artin 1955'te, birçok aile henüz bilinmezken, doğrusal grupların mertebelerini karşılaştırdı [@artin1955]. Birbirinden farklı üç basit grubun mertebeleri hiçbir zaman aynı değildir.

Madde 2'deki iki grup $B_m$ ve $C_m$ tiplerine aittir. Tabloda ikisinin çarpımı da böleni 2 de aynıdır. $m = 2$ için iki grup izomorftur, çift sayı olan $q$ için de öyledir.

::: example ex:cfsg-smallest-pair (2. maddenin en küçük çifti)
$m = 3$ ve $q = 3$ olsun. $\mathrm{P}\Omega_7(3)$ ve $\mathrm{PSp}_6(3)$ gruplarının ikisinin de mertebesi şudur:
$$
\tfrac12 \cdot 3^9 (3^2 - 1)(3^4 - 1)(3^6 - 1) = \tfrac12 \cdot 19683 \cdot 8 \cdot 80 \cdot 728 = 4585351680 .
$$ {#eq:cfsg-smallest-pair}
Mertebesi 2 olan elemanlar onları birbirinden ayırır. $\mathrm{P}\Omega_7(3)$'te böyle bir elemanın, boyutu 2, 4 ya da 6 olan bir uzay üzerinde $-1$ özdeğeri vardır ve üç boyutun hepsi ortaya çıkar. Demek ki en az üç eşlenik sınıfı vardır. $\mathrm{PSp}_6(3)$'te iki tane vardır. Biri $g^2 = 1$ olan $g \ne \pm 1$ matrislerinden, öbürü $g^2 = -1$ olanlardan gelir.
:::

## Bir mertebeden bir ada

Liste sonsuzdur, dolayısıyla arama bir sınır gerektirir. Sabit bir tip için mertebe, $q$'ya göre polinomların bir çarpımının küçük bir $c$ sayısına bölümüdür. Çarpım $q$ ile birlikte artar. Demek ki her $c$ için en çok bir $q$ vardır ve aralıkları yarıya bölen bir arama onu bulur. $n$ sayısını çarpanlara ayırmak gerekmez.

::: algorithm alg:cfsg-recognize (Bir mertebeye ait adlar) {lean="none: checked by the Go tests"}
Girdi: bir $n$ doğal sayısı. Çıktı: izomorfizma farkıyla, mertebesi $n$ olan, değişmeli olmayan bütün sonlu basit gruplar.

1. $k!/2 \le n$ olduğu sürece $k = 5, 6, \dots$ için $n$'yi $k!/2$ ile karşılaştırın.
2. @thm:liet-table tablosundan bir tipi $m$ sayısıyla birlikte ve son sütunun alabileceği bir $c$ değerini alın. $F(q)$ üçüncü sütun olsun. $F(2) > cn$ ise bu tipi bırakın. Değilse $F(q) \le cn$ olan en büyük $q$ tam sayısını bulun.
3. $F(q) = cn$ olup olmadığını, $q$'nun bir asalın kuvveti olup olmadığını ve $c$'nin bu $q$ için doğru sayı olup olmadığını test edin. Bunların hepsi doğruysa ve tablo bu tip için $q$'ya izin veriyorsa grubu yazın. Teoremin istisnalarını ve Kısım 11.2'deki ikinci adları dışarıda bırakın.
4. Adım 2 ve 3'ü bütün tipler ve bütün $c$'ler için yineleyin. Bunlar sonlu sayıdadır, çünkü $F(2)$, $m$ ile birlikte hızla büyür ve $c \le m + 1$'dir.
5. $n$'yi 26 sporadik grubun mertebeleriyle ve 17 971 200 ile karşılaştırın.
:::

Adım 1-5, @thm:cfsg-classification listesindeki, mertebesi $n$ olan her grubu bulur. Listenin bütün basit grupları içermesi ise sınıflandırmanın kendisidir. Demek ki çıktı yalnızca bu teoremi kullanırsak tamdır.

```go file=examples/A15/cfsg/recognize.go region=recognize
    for k, order := int64(5), big.NewInt(60); order.Cmp(n) <= 0; {
        if order.Cmp(n) == 0 {
            names = append(names, fmt.Sprintf("A_%d", k))
        }
        k++
        order = new(big.Int).Mul(order, big.NewInt(k))
    }
    for _, f := range families(n) {
        _, _, values := f.formula()
        for _, c := range values {
            product := new(big.Int).Mul(n, big.NewInt(int64(c)))
            q := largest(product, f.Universal)
            if f.Universal(q).Cmp(product) != 0 || f.Center(q) != c {
                continue
            }
            if p, e := PrimePower(q); e > 0 && f.allowed(q, p, e) {
                names = append(names, f.Name(q))
            }
        }
    }
    for _, s := range append(Sporadic(), Simple{"2F_4(2)'", Tits}) {
        if s.Order.Cmp(n) == 0 {
            names = append(names, s.Name)
        }
    }
```

`TestRecognize` bunu, $10^8$'den küçük mertebeli her basit grubun ve her sporadik grubun mertebesi için çalıştırır ve doğru adları geri alır. `TestBelow`, mertebesi 1 000 000'dan küçük olan grupları sayar. Kısım 11.1'in söylediği gibi 56 grup ve 55 mertebe bulur.

::: example ex:cfsg-25920 (Mertebesi 25 920 olan bir basit grup)
$S$, $|S| = 25\,920 = 2^6 \cdot 3^4 \cdot 5$ olan bir basit grup olsun. Elle arıyoruz ve @ex:cfsg-7920 örneğindeki gibi asalların mertebeyi bölen en büyük kuvvetlerini kullanıyoruz. $8!/2 = 20\,160$ ve $9!/2 = 181\,440$ olduğundan hiçbir $k!/2$ sayısı 25 920 değildir. Tabloda $q^N$, $64$, $81$ ya da $5$ olmalıdır.

- $N = 1$ için $q = 64, 81, 5$ olan $\mathrm{PSL}_2(q)$ gruplarının mertebeleri 262 080, 265 680 ve 60'tır.
- $N = 2$ için yalnızca $\mathrm{Sz}(8)$ olabilir ve onun mertebesi 29 120'dir.
- $N = 3$ için $q = 4$'tür. Mertebeler $\mathrm{PSL}_3(4)$ için 20 160 ve $\mathrm{PSU}_3(4)$ için 62 400'dür. ${}^2G_2$ tipi 3'ün bir kuvvetini gerektirir.
- $N = 4$ için $q = 3$'tür. $\mathrm{PSp}_4(3)$ grubunun mertebesi $3^4 \cdot 8 \cdot 80/2 = 25\,920$'dir.
- $N = 6$ için $q = 2$'dir. Tipler $A_3$, ${}^2A_3$ ve $G_2$'dir ve sayılar $20\,160$, $25\,920$ ve $12\,096$'dır.

Hiçbir sporadik grubun mertebesi bu değildir, istisnaların komütatör alt gruplarınınki de değildir. Demek ki $S$, $\mathrm{PSp}_4(3)$ ya da $\mathrm{PSU}_4(2)$'dir. Kısım 11.2'deki tabloya göre bunlar aynı grubun iki adıdır.
:::

## Bir permütasyon grubundan bir ada

$G$ permütasyonlarla verilmiş olsun. Bir sabitleyen zinciri $|G|$'yi verir (@alg:alt-schreier-sims) ve @alg:cfsg-recognize adları verir. Yalnızca bir ad varsa iş bitmiştir. İki ad varsa $G$'nin bir özelliği daha gerekir. 20 160 mertebesi için mertebesi 15 olan elemanlar karar verir.

- $A_8$'de mertebesi 15 olan bir eleman, uzunluğu 3 olan bir devir ile uzunluğu 5 olan bir devrin çarpımıdır. Bunlardan $\binom{8}{3} \cdot 2 \cdot 4! = 2688$ tane vardır. Bu, grubun $2688/20\,160 = 2/15$'idir.
- $\mathrm{PSL}_3(4)$ grubunun mertebesi 15 olan elemanı yoktur. `TestNameGroup` onun bütün elemanlarına bakar.

Bu yüzden program zincirden 100 rastgele eleman alır. Mertebesi 15 olan bir eleman, grubun $A_8$ olduğunu ispatlar. Hiç yoksa cevap $\mathrm{PSL}_3(4)$'tür. Bu cevap en çok $(13/15)^{100} < 10^{-6}$ olasılıkla yanlıştır. @alg:prim-giant algoritmasındaki gibi hata yalnızca bir yandadır.

```go file=examples/A15/cfsg/recognize.go region=name
    g := permgroup.New(len(gens[0]), gens)
    names := Recognize(g.Order())
    if len(names) == 2 && names[0] == "A_8" {
        for range 100 {
            if g.Random(r).Order() == 15 {
                return names[:1]
            }
        }
        return names[1:] // wrong with probability (13/15)^100 at most
    }
```

On iki kartın iki karıştırması için program 95 040 mertebesini bulur ve $M_{12}$ yazar. @thm:cfsg-orders teoreminin 2. maddesindeki çiftler için iki adı da döndürür.

::: pitfall pit:cfsg-not-simple (Grup basit olmalıdır)
Mertebe bir gruba yalnızca *basit* gruplar arasında ad verir. Devirli $\mathbb{Z}/60$ grubunun mertebesi $A_5$'inkiyle aynıdır. Demek ki önce $G$'nin basit olduğu, örneğin bloklar üzerindeki etkisinden ve normal alt gruplarından bilinmelidir. Program bunu test etmez.
:::

Ad, işin sonu değildir. $G$'de hesap yapmak için $G$'den bilinen gruba, iki yönde de, bir izomorfizma istenir. Buna *kurucu tanıma* denir ve bu başka yöntemler gerektirir.

::: check chk:cfsg-computing
1. Bir basit grubun mertebesi $5616 = 2^4 \cdot 3^3 \cdot 13$'tür. Adını elle bulun.
2. Program bir basit grup için “$A_8$”, bir başkası için “$\mathrm{PSL}_3(4)$” cevabını verir. İki cevaptan hangisi yanlış olabilir?
3. Mertebesi 7920 olan bir grup verilmiştir. Bu grup $M_{11}$ midir?
:::
