---
title: "Γ₀'a kadar kodlar"
source: content/F13-proof-theory/11-predicativity/03-pdic-codes.md
source_hash: "8f447f91"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 3'te $\varepsilon_0$'ın altındaki her ordinal, tek bir $\omega^a$ işaretiyle yazılan sonlu bir ifadeye dönüştü. Bir program böyle iki ifadeyi karşılaştırır ve bir aritmetik teorisi onlardan söz edebilir. $\omega$'nın kuvvetinin yerine $\varphi_{\alpha}$ fonksiyonlarını koyarak aynısını $\Gamma_0$'ın altındaki bütün ordinaller için istiyoruz.

Yeni bir güçlük vardır. $\varepsilon_0$ ordinali $\varphi_1(0)$'dır, ama aynı zamanda $\varphi_0(\varepsilon_0)$ ve $\varphi_0(\varphi_0(\varepsilon_0))$'dır. Her ordinalin *tek bir* ifadesi olacaksa öbürlerini yasaklamalıyız.

## Normal biçim

::: theorem thm:pdic-normal-form ($\Gamma_0$'ın altında normal biçim) {lean="none: planned in math3-lean from Ordinal.invVeblen₁ and Ordinal.invVeblen₂ of Mathlib"}
$0 < \gamma < \Gamma_0$ olan her $\gamma$ ordinali, tam olarak bir yolla
$$ \gamma = \varphi_{\alpha_1}(\beta_1) + \varphi_{\alpha_2}(\beta_2) + \dots + \varphi_{\alpha_n}(\beta_n) $$ {#eq:pdic-normal-form}
biçiminde yazılabilir; burada $n \ge 1$'dir, değerler soldan sağa artmaz ve bütün $i$ için $\alpha_i < \varphi_{\alpha_i}(\beta_i)$ ve $\beta_i < \varphi_{\alpha_i}(\beta_i)$'dir.
:::

::: proof

1. *Bir terim yeterlidir.* Cantor normal biçimi $\gamma$'yı tek bir yolla, $\omega$'nın artmayan kuvvetlerinin toplamı olarak yazar (@thm:oar-cantor-normal-form; eşit terimler yan yana yazılır). Her $\varphi_{\alpha}(\beta)$ değeri $\omega$'nın bir kuvvetidir. Demek ki şunu göstermeliyiz: $\omega$'nın $\pi < \Gamma_0$ olan her $\pi$ kuvveti, $\alpha, \beta < \pi$ olmak üzere, tam olarak bir yolla $\varphi_{\alpha}(\beta)$'dır.
2. *Bir yol vardır.* $\pi \le \varphi_{\pi}(0)$'dır ve bunlar eşit değildir, çünkü $\pi < \Gamma_0$'dır. Demek ki $\pi < \varphi_{\pi}(0) \le \varphi_{\pi}(\pi)$ olur. Bu yüzden $\varphi_{\alpha}(\pi) \ne \pi$ olan en küçük bir $\alpha$ vardır. $\gamma < \alpha$ olan bütün $\varphi_{\gamma}$'lar $\pi$'yi yerinden oynatmaz, dolayısıyla $\pi$, $\varphi_{\alpha}$'nın bir değeridir ($\alpha = 0$ için bunun nedeni $\pi$'nin $\omega$'nın bir kuvveti olmasıdır). $\pi = \varphi_{\alpha}(\beta)$ olsun. O zaman $\beta \le \pi$'dir ve $\alpha$'nın seçimi gereğince $\beta \ne \pi$'dir. Aynı biçimde $\alpha \le \varphi_{\alpha}(0) \le \pi$'dir ve $\alpha = \pi$, $\varphi_{\pi}(0) = \pi$ verirdi.
3. *Yalnızca bir tane vardır.* $\beta, \delta < \pi$ olmak üzere $\pi = \varphi_{\alpha}(\beta) = \varphi_{\gamma}(\delta)$ olsun. $\alpha < \gamma$ ise @prop:pdic-compare $\beta = \varphi_{\gamma}(\delta) = \pi$ verir ve bu yanlıştır. Simetri gereğince $\gamma < \alpha$ da yanlıştır. Demek ki $\alpha = \gamma$ ve o zaman $\beta = \delta$ olur.
:::

$\alpha_i$ üzerindeki koşul, adım 2'nin gösterdiği gibi, $\Gamma_0$'ın altında her zaman doğrudur. $\varphi_0(\varepsilon_0)$'ı yasaklayan, $\beta_i$ üzerindeki koşuldur. Bunun geçerli olup olmadığını $\beta$'nın normal biçiminden görebiliriz: $\alpha, \beta < \Gamma_0$ için, ancak ve ancak $\beta$'nın normal biçimi $\gamma > \alpha$ olan tek bir $\varphi_{\gamma}(\delta)$ terimi ise $\varphi_{\alpha}(\beta) = \beta$ olur.

Nedeni şudur. $\beta$ bu biçimdeyse $\varphi_{\alpha}$ onu yerinden oynatmaz. Şimdi $\varphi_{\alpha}(\beta) = \beta$ olsun. O zaman $\beta$, $\omega$'nın bir kuvvetidir, dolayısıyla normal biçimi $\delta < \beta$ olan tek bir $\varphi_{\gamma}(\delta)$ terimidir. $\varphi_{\alpha}(\beta) = \varphi_{\gamma}(\delta)$'dan, $\gamma = \alpha$ ise $\beta = \delta$ elde ederiz; @prop:pdic-compare içindeki durum 3 gereğince $\gamma < \alpha$ ise de aynısını elde ederiz. İkisi de yanlıştır, dolayısıyla $\gamma > \alpha$'dır.

## Kodlar

Şimdi ordinalleri unutup ifadeleri tutuyoruz. Sıradaki tanım ile kodların sıralaması birbirine bağlıdır. İkisi de *boyut*, yani $\varphi$ işaretlerinin sayısı üzerinde özyinelemeyle ilerler.

::: definition def:pdic-code ($\Gamma_0$'ın altındaki kodlar) {lean="none: planned in math3-lean with an own type of codes"}

1. Bir $\varphi_a(b)$ *terimi*, $b$, $a < c$ olan tek bir $\varphi_c(d)$ terimi olmayacak biçimde, $a$ ve $b$ kodlarından oluşan bir ikilidir.
2. Bir *kod*, soldan sağa artmayan terimlerin sonlu bir toplamıdır. Boş toplam $0$'dır.

Kodların $<$ sıralaması @alg:pdic-compare içindeki sıralamadır.
:::

::: algorithm alg:pdic-compare (İki kodu karşılaştırma) {lean="none: planned in math3-lean with an own type of codes"}
Girdi: $a$ ve $b$ kodları. Çıktı: $<$, $=$ ya da $>$.

1. $a$ ve $b$'nin birinci terimlerini adım 3 ile karşılaştırın, sonra ikinci terimlerini ve böyle sürdürün. Terimlerin farklı olduğu ilk yerde, bu yerin cevabını döndürün.
2. Böyle bir yer yoksa terim sayılarının karşılaştırılmasının cevabını döndürün.
3. İki $\varphi_c(d)$ ve $\varphi_e(f)$ terimini karşılaştırmak için $c$ ile $e$'yi karşılaştırın. $c = e$ ise $d$ ile $f$'yi karşılaştırın. $c < e$ ise $d$ ile $\varphi_e(f)$ kodunu karşılaştırın. $c > e$ ise $\varphi_c(d)$ kodu ile $f$'yi karşılaştırın. Cevabı döndürün.
:::

Adım 3, @prop:pdic-compare önermesidir; adım 1 ve 2, Cantor normal biçimlerini karşılaştırır (@prop:oar-normal-compare). Demek ki bir kodu bir ordinal olarak okursak algoritma doğru cevabı verir. @thm:pdic-normal-form gereğince $\Gamma_0$'ın altındaki her ordinalin tam olarak bir kodu vardır.

*Algoritma biter mi?* Karşılaştırdığımız iki şeydeki $\varphi$ işaretlerini sayın. Adım 1, iki toplamdan onların iki terimine geçer ve sayı artmaz. Adım 3 önce $c$ ile $e$'yi karşılaştırır ve en dıştaki iki işaret gitmiştir. $c = e$ durumunda aynısı $d$ ve $f$ için doğrudur. $c < e$ durumunda $d$ ile $\varphi_e(f)$'yi karşılaştırırız, dolayısıyla solda $\varphi_c$ ve $c$'nin tamamı gitmiştir. $c > e$ durumunda aynısı sağda olur. Demek ki her adım 3, sayısı daha küçük olan karşılaştırmalara götürür.

::: example ex:pdic-codes (Bazı kodlar)
$\varphi_0(0)$ için $1$, $n$ tane $1$ teriminin toplamı için $n$ yazarız. Demek ki $\omega$, $\varphi_0(1)$'dir ve $\varepsilon_0$, $\varphi_1(0)$'dır.

1. $\varphi_1(\varphi_2(0))$ ordinalinin kodu $\varphi_2(0)$'dır. $\varphi_1(\varphi_2(0))$ ifadesi bir terim değildir, çünkü argümanı daha büyük $2$ indisli tek bir terimdir.
2. Ama $\varphi_1(\varphi_2(0) + 1)$ bir terimdir, çünkü argüman iki terimin toplamıdır.
3. @ex:pdic-epsilon-one içindeki $\alpha_1 = \omega^{\varepsilon_0 + 1}$ ve $\alpha_2 = \omega^{\alpha_1}$ ordinallerinin kodları $\varphi_0(\varphi_1(0) + 1)$ ve $\varphi_0(\varphi_0(\varphi_1(0) + 1))$'dir.
4. $\varphi_1(\varphi_2(0) + 1)$ ile $\varphi_2(1)$'i karşılaştırmak için algoritma $1 < 2$ indislerini karşılaştırır. Sonra $\varphi_2(0) + 1$ ile $\varphi_2(1)$'i karşılaştırır. Birinci terimlerin indisi aynıdır ve $2$'dir; argümanları $0 < 1$'dir. Demek ki cevap, @ex:pdic-compare-two içindeki gibi, $<$ olur. @fig:pdic-codes içinde bu ikisinden birincisi, ikinci bir terimle birlikte vardır.
:::

::: figure fig:pdic-codes {fig=f13-pdic-codes width=0.92}
Bir ağaç olarak $\varphi_1(\varphi_2(0) + 1) + \omega$ kodu. Yuvarlak bir düğüm bir koddur ve altındaki kareler soldan sağa onun terimleridir. Her karenin iki dalı vardır: solda indisine, sağda argümanına gider. Kodda sekiz kare vardır, dolayısıyla boyutu 8'dir.
:::

Bölüm 3'ün kodları hâlâ buradadır. Her $\omega^a$ için $\varphi_0(a)$ yazın. Hiçbir indis $0$'dan büyük değildir, dolayısıyla hiçbir şey yasaklanmaz ve karşılaştırma eskisidir, çünkü adım 3'te her zaman $c = e$'dir.

Go dilinde bir kod bir terim listesidir ve bir terimin alanları iki koddur. Program algoritmayı satır satır izler. Burada `single(t)`, tek terimi `t` olan koddur.

```go file=examples/F13/veblen/code.go region=compare
// Compare returns -1, 0 or 1 if a is smaller than b, equal to b or larger than b (alg:pdic-compare).
func Compare(a, b Code) int {
    for i := 0; i < len(a.terms) && i < len(b.terms); i++ {
        if c := compareTerms(a.terms[i], b.terms[i]); c != 0 {
            return c // the first terms that differ decide
        }
    }
    return cmp.Compare(len(a.terms), len(b.terms))
}

// compareTerms compares two values with the three cases of prop:pdic-compare.
func compareTerms(s, t Term) int {
    switch c := Compare(s.Index, t.Index); {
    case c < 0:
        return Compare(s.Arg, single(t))
    case c > 0:
        return Compare(single(s), t.Arg)
    default:
        return Compare(s.Arg, t.Arg)
    }
}
```

## Zayıf bir teorinin onlar hakkında bildiği

Kodları bilinen biçimde, bir kodun her parçasının numarası kodun numarasından küçük olacak biçimde numaralayın. O zaman bir sayının bir kodun numarası olup olmadığı ve $a < b$ olup olmadığı, daha küçük durumlar üzerinde özyinelemeyle bulunur. Demek ki iki soru da, Bölüm 3'ün kodları için olduğu gibi (@alg:onot-compare), ilkel özyinelemelidir.

Dolayısıyla zayıf bir teori $\Gamma_0$'ın altındaki her ordinalden söz edebilir. Bu ordinal, bir karşılaştırma kuralı olan sonlu bir nesnedir. Sıralamanın doğrusal olması da sonlu nesneler hakkında bir ifadedir. Ama onun bir *iyi sıralama* olması, yani hiçbir sonsuz kod dizisinin azalmaması başka türden bir ifadedir. Bizim için bu, @thm:pdic-normal-form teoreminden çıkar, çünkü ordinaller iyi sıralıdır. Bunu ispatlamak için bir teorinin ne kadar güçlü olması gerekir? Sonraki kısım bunu tek bir adım için, bir $X$ sıralamasından $\omega^X$'e geçiş için kesin olarak cevaplar.

::: check chk:pdic-codes

1. $\varphi_0(\varphi_1(3))$, $\varepsilon_0^2$ ve $\varphi_2(\varphi_1(5))$'in kodlarını bulun.
2. $\varphi_0(\varphi_1(0))$ ve $\varphi_0(0) + \varphi_0(1)$ ifadeleri @def:pdic-code içindeki hangi kuralı bozar?
3. $\varphi_1(\varphi_0(\varphi_2(0) + 1))$ ile $\varphi_2(1)$'i algoritmayla karşılaştırın.
:::
