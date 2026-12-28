---
title: Geri okunabilen kodlar
source: content/P5-information-theory/05-source-coding/02-srcd-codes.md
source_hash: "415ab1c1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Basamaklar, $D \ge 2$ olmak üzere $0, 1, \ldots, D - 1$'dir. Kelime, basamakların sonlu bir listesidir. İki kelimeyi yan yana yazarak birlikte oluşturdukları daha uzun kelimeyi gösteririz; örneğin $01$ ile $1$, $011$ verir.

::: definition def:srcd-uniquely-decodable (Tek türlü çözülebilen kod) {lean="none: Mathlib has it as InformationTheory.IsUniquelyDecodable, for a set of words"}
Sonlu ya da sayılabilir bir $\mathcal{X}$ alfabesi için bir kod, her $x$ harfine boş olmayan bir $c(x)$ basamak kelimesini, harfin kod kelimesini verir. $c(x)$'in uzunluğu $\ell_x \ge 1$'dir. Bir $x_1 x_2 \ldots x_n$ metninin kod kelimesi $c(x_1) c(x_2) \ldots c(x_n)$'dir. Farklı iki metnin kod kelimeleri her zaman farklıysa koda **tek türlü çözülebilen kod** (uniquely decodable code) denir. Metinlerin uzunlukları herhangi $m, n \ge 1$ sayıları olabilir, $m \ne n$ de olabilir.
:::

Tek harflik metinler de buna dahildir. Demek ki farklı harflerin kod kelimeleri farklıdır ve bir kelimeler kümesi için “$\{0, 10, 11\}$ kodu” da diyebiliriz. Tanım farklı uzunluktaki metinlerden söz eder, çünkü okuyucu yalnızca basamakları görür ve kaç harf olduğunu bilmez. @sec:srcd-opening kısmındaki C kodunda harflerin kelimeleri farklıdır, ama $aa$ ile $c$'nin kod kelimesi aynıdır.

Boş olabilen bir $r$ kelimesi için $v = ur$ ise $u$ kelimesi $v$ kelimesinin bir önekidir. Hiçbir kod kelimesi başka bir kod kelimesinin öneki değilse koda önek kodu deriz. D12, iki basamaklı böyle kodları aynı adla, önek kodları adıyla inceler (@def:grd-prefix-code). Bir önek kodu tek türlü çözülebilir. Aynı metnin iki önekinden kısa olanı uzun olanın önekidir, bu yüzden metin yalnızca bir kod kelimesiyle başlar. Onu çıkarın ve devam edin. Bir gecikme de yoktur, çünkü bir kod kelimesini son basamağında tanırız.

Karşıtı yanlıştır. $\{0, 01, 11\}$ kodu bir önek kodu değildir, ama ters çevrilmiş $0$, $10$, $11$ kelimeleri bir önek kodudur. Demek ki her metni sonundan okuyabiliriz. Baştan okursak beklememiz gerekir. 0'dan sonra birçok 1 basamağı gelir ve metnin $0$ ile mi yoksa $01$ ile mi başladığını bize yalnızca bu basamakların sayısı söyler.

## Sardinas ve Patterson testi

Sonlu bir kod için bir test vardır. Bir metnin iki okunuşunu karşılaştırın. Başta bir kod kelimesi ötekinden uzundur ve onun bir kalanı dışarı taşar. Öteki okunuşun sonraki kod kelimesi bu kalanla uyuşmak zorundadır.

Kesin kural şudur. İlk kalanlar, iki $c$ ve $c'$ kod kelimesi için $c \, r = c'$ olan boş olmayan $r$ kelimeleridir. Bir $s$ kalanından ve bir $c$ kod kelimesinden, $r$ her zaman boş olmamak üzere, iki durumda yeni bir $r$ kalanı elde ederiz: $s \, r = c$ ise ya da $c \, r = s$ ise. Kodun kalanları, ilk kalanlardan sonlu sayıda adımda ulaştığımız bütün kelimelerdir.

::: example ex:srcd-rests (İki küçük kod)
$\{0, 01, 11\}$ kodunu alın. Tek ilk kalan, $0 \cdot 1 = 01$'den gelen 1'dir. 1 kalanı 11 kod kelimesinin önekidir ve bu yine 1 kalanını verir. Başka kalan yoktur. Hiçbir kalan bir kod kelimesi değildir.

$\{0, 01, 10\}$ kodunu alın. İlk kalan yine 1'dir. 10 kod kelimesinin önekidir ve bu 0 kalanını verir. Şimdi 0 bir kod kelimesidir. Adımları geriye doğru izleyin: 010 metninin $0 \cdot 10$ ve $01 \cdot 0$ olmak üzere iki okunuşu vardır. @fig:srcd-rests iki durumu da gösteriyor.
:::

::: figure fig:srcd-rests {fig=p5-srcd-rests panels=2 width=1.0}
$\{0, 01, 11\}$ ve $\{0, 01, 10\}$ kodlarının kalanları. Bir kalandan bir kalana giden okun üzerinde, adımı yaptıran kod kelimesi yazar. Sağ paneldeki 0 kalanından 01 kod kelimesi 1'e geri götürür. Sol panelde 1 kalanı sonsuza kadar geri gelir. Sağ panelde çift çerçeveli 0 kalanı bir kod kelimesidir, bu yüzden 010 metninin iki okunuşu vardır.
:::

::: theorem thm:srcd-sardinas-patterson (Sardinas ve Patterson testi) {lean="none: not in Mathlib"}
$C$, boş olmayan kelimelerin sonlu bir kümesi olsun. $C$ kodu ancak ve ancak kalanlarının hiçbiri bir kod kelimesi değilse tek türlü çözülebilir. Kalanlarının sayısı en çok kod kelimelerinin uzunluklarının toplamıdır.
:::

::: proof
Her kalan bir kod kelimesinin son parçasıdır: bu, ilk kalanlar için doğrudur ve iki adım da onu korur. $\ell$ uzunluğundaki bir kelimenin boş olmayan $\ell$ son parçası vardır. Bu, kalanların sayısı için sınırı verir.

*Kod kelimesi olan bir kalan iki okunuş verir.* Her $s$ kalanı için $i, j \ge 1$, $u_1 \ne v_1$ ve
$$ u_1 \ldots u_i \, s = v_1 \ldots v_j . $$ {#eq:srcd-rest}
koşullarını sağlayan $u_1, \ldots, u_i$ ve $v_1, \ldots, v_j$ kod kelimeleri olduğunu öne sürüyoruz. Bir $c \, r = c'$ ilk kalanı için $u_1 = c$ ve $v_1 = c'$ alın; $r$ boş olmadığı için bunlar farklıdır. Şimdi @eq:srcd-rest, $s$ için geçerli olsun. $s \, r = c$ ise $r$'yi iki tarafın da sonuna yazın: $u_1 \ldots u_i \, c = v_1 \ldots v_j \, r$. $c \, r = s$ ise $u_1 \ldots u_i \, c \, r = v_1 \ldots v_j$ olur. İki durumda da yeni $r$ kalanının aynı biçimde bir eşitliği vardır ve $u_1$ ile $v_1$ hâlâ ilk kelimelerdir. Bu, iddiayı ispatlar. $s$'nin kendisi bir kod kelimesiyse @eq:srcd-rest bir metne, ilk kelimeleri farklı olan iki okunuş verir. Demek ki $C$ tek türlü çözülemez.

*İki okunuş böyle bir kalan verir.* Bir metnin iki farklı okunuşu olsun. Baştaki eşit kod kelimelerini çıkarın. Okunuşlardan biri ötekinden önce bitemez, çünkü kelimeler boş değildir. Demek ki ilk kelimeleri farklı olan iki okunuşa sahip bir metin elde ederiz. Böyle bütün metinler arasında $t$ en kısalardan biri olsun. $t$'de, okunuşlardan birinin bir kod kelimesinin bittiği yerleri işaretleyin. İki okunuş da $t$'nin sonunda biter. Daha önceki hiçbir yerde ikisinin birden işareti yoktur, çünkü $t$'nin o yere kadarki parçası aynı türden daha kısa bir metin olurdu.

$m_1 < m_2 < \cdots < m_N$ işaretli yerler olsun; burada $m_N$, $t$'nin sonudur. $k < N$ için $m_k$ işareti tek bir okunuşa aittir. Öteki okunuşta bir kod kelimesi $m_k$ yerinin üzerinden geçer. $f_k > m_k$ bu kelimenin sonu, $s_k$ da $t$'nin $m_k$'den $f_k$'ye kadarki parçası olsun. Her $s_k$'nin bir kalan olduğunu ve $s_{N-1}$'in bir kod kelimesi olduğunu gösteriyoruz.

$k = 1$ için iki kod kelimesi de $t$'nin başında başlar. Kısa olan $m_1$'de, uzun olan $f_1$'de biter, bu yüzden $s_1$ bir ilk kalandır. Adım için $c$, bu işaretin okunuşunda $m_k$'de başlayan kod kelimesi, $g$ de onun sonu olsun. O zaman $m_{k+1}$, $g$ ile $f_k$'nin küçüğüdür.

- $g < f_k$ ise, $r$, $g$'den $f_k$'ye kadarki parça olmak üzere $s_k = c \, r$ olur. Demek ki $r = s_{k+1}$ bir kalandır.
- $g > f_k$ ise, $r$, $f_k$'den $g$'ye kadarki parça olmak üzere $c = s_k \, r$ olur. Yine $r = s_{k+1}$ bir kalandır.
- $g = f_k$ ise orada iki okunuşun da işareti vardır, bu yüzden burası $t$'nin sonudur. O zaman $k = N - 1$ ve $s_k = c$ olur.

Üçüncü durum sonda gelir ve orada $s_{N-1}$ kalanı bir kod kelimesidir.
:::

Buna **Sardinas-Patterson testi** (Sardinas-Patterson test) denir. Test sona erer, çünkü sonlu sayıda kalan vardır. Program kuralı satır satır izler. İlk döngüler $\lvert C \rvert^2$ kod kelimesi çiftine bakar, ana döngü ise bir kalan ile bir kod kelimesinden oluşan her çifte bir kez bakar.

```go file=examples/P5/coding/coding.go region=rests
// Rests returns the rests of the code in the order in which they are found,
// and true if no rest is a code word, so if the code is uniquely decodable.
func Rests(code []string) (rests []string, ok bool) {
    add := func(long, short string) { // the rest of long after short
        r, found := strings.CutPrefix(long, short)
        if found && r != "" && !slices.Contains(rests, r) {
            rests = append(rests, r)
        }
    }
    for _, c := range code {
        for _, d := range code {
            add(d, c)
        }
    }
    for i := 0; i < len(rests); i++ { // the list grows inside the loop
        for _, c := range code {
            add(c, rests[i])
            add(rests[i], c)
        }
    }
    for _, r := range rests {
        if slices.Contains(code, r) {
            return rests, false
        }
    }
    return rests, true
}
```

İspat sonsuz kodlar için de geçerlidir, ama kalanların listesi sonsuz olabilir ve o zaman program sona ermez.

::: check chk:srcd-codes
1. Bir önek kodunun hiç kalanı yoktur. Neden?
2. Testi $\{1, 011, 01110\}$ koduna uygulayın ve test olumsuz çıkarsa iki okunuşu olan bir metin bulun.
3. $\{0, 1, 2\}$ kodu, 0, 1, 2 basamaklarından oluşan bir $w$ kelimesi eklenince herhangi bir durumda tek türlü çözülebilir mi?
:::
