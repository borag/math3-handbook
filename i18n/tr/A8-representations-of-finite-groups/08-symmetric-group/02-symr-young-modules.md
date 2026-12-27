---
title: "Young alt grupları ve permütasyon modülleri"
source: content/A8-representations-of-finite-groups/08-symmetric-group/02-symr-young-modules.md
source_hash: "6a2056db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_n$ grubunun, $\{1, \dots, n\}$'yi büyüklükleri verilen bloklara ayırmanın her yolu için bir permütasyon temsili vardır. Bu temsilleri yazmak kolaydır, karakterlerini hesaplamak da kolaydır. Bu kısım onları kurar.

## Young alt grupları

$\lambda = (\lambda_1, \dots, \lambda_k)$, $n$'nin bir bölüntüsü olsun. $\{1, \dots, n\}$'yi ardışık sayılardan oluşan şu bloklara ayırın:
$$ R_1 = \{1, \dots, \lambda_1\}, \quad R_2 = \{\lambda_1 + 1, \dots, \lambda_1 + \lambda_2\}, \quad \dots, \quad R_k . $$

::: definition def:symr-young-subgroup (Young alt grubu)
$i = 1, \dots, k$ için $\sigma(R_i) = R_i$ olan $\sigma \in S_n$ permütasyonlarının $S_\lambda$ alt grubuna **Young alt grubu** (Young subgroup) denir.
:::

::: lean def:symr-young-subgroup
:::

$S_\lambda$'daki bir permütasyon, her blok için bir tane olmak üzere, blokların permütasyonlarının bir listesidir. Demek ki $S_\lambda \cong S_{\lambda_1} \times \dots \times S_{\lambda_k}$ ve $|S_\lambda| = \lambda_1! \cdots \lambda_k!$ olur. Örneğin $S_{(n)} = S_n$, $S_{(1^n)} = 1$ ve $S_{(2, 2)} = \{1, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$'tür. $B_1, \dots, B_k$, $\{1, \dots, n\}$'yi $|B_i| = \lambda_i$ olacak biçimde ayıran herhangi bloklar ise $s(R_i) = B_i$ olan bir $s \in S_n$ seçin. O zaman bütün $B_i$'lerin sabitleyeni $sS_\lambda s^{-1}$'dir. Demek ki blokların sırası ve elemanlarının seçimi $S_\lambda$'yı yalnızca bir eşleniğiyle değiştirir.

## Tabloitler

$\lambda$'nın diyagramının bir doldurması, $1, \dots, n$ sayılarını diyagramın kutularına, her kutuda bir sayı olacak biçimde koyar. $S_n$ grubu doldurmalar üzerinde etki eder: $\sigma t$, $t$'nin her $a$ elemanının yerine $\sigma(a)$ koyar.

::: definition def:symr-tabloid (Tabloit)
$\lambda$'nın iki doldurmasından birinin her satırında, ötekinin aynı satırındaki sayılar kümesi bulunuyorsa bu iki doldurma satırca denktir. Satırca denk doldurmaların bir sınıfına, şekli $\lambda$ olan bir **tabloit** (tabloid) denir. Bir $t$ doldurmasının tabloidini $\{t\}$ ile gösteririz.
:::

::: lean def:symr-tabloid
:::

Demek ki bir tabloit, $\{1, \dots, n\}$'yi örten ve $|T_i| = \lambda_i$ olan ayrık kümelerin bir $(T_1, \dots, T_k)$ listesidir: bir doldurmanın satırları, satır içinde bir sıra olmadan. Onu, yalnızca satırların arasında çizgiler bulunan bir doldurma olarak çizeriz. $\sigma\{t\} = \{\sigma t\}$ kuralı iyi tanımlıdır, çünkü $\sigma$ eşit satırları eşit satırlara götürür. Şekli $\lambda$ olan tabloitlerin sayısı şu multinom katsayısıdır:
$$ \frac{n!}{\lambda_1!\, \lambda_2! \cdots \lambda_k!} , $$
çünkü $n!$ doldurma, her birinde $\lambda_1! \cdots \lambda_k!$ doldurma bulunan sınıflara ayrılır. @fig:symr-tabloids şekli $(2, 2)$ olan $6$ tabloidi gösterir.

::: figure fig:symr-tabloids {fig=a8-symr-tabloids width=0.95}
Şekli $(2, 2)$ olan altı tabloit. Her biri üst satırdaki iki sayının bir seçimidir; öteki iki sayı alt satırı oluşturur. Üst satırı $\{1, 2\}$, alt satırı $\{3, 4\}$ olan tabloidi $S_{(2, 2)}$ sabit bırakır ve bu tabloidin $S_4$ altındaki yörüngesi altısının hepsidir.
:::

## Permütasyon modülleri

::: definition def:symr-permutation-module (Young permütasyon modülü)
$S_n$'nin, şekli $\lambda$ olan tabloitler üzerindeki, $\mathbb{C}$ üzerinde $M^\lambda$ permütasyon temsiline (@def:rgal-permutation) **Young permütasyon modülü** (Young permutation module) denir. Karakteri $\xi^\lambda$ ile gösterilir.
:::

::: lean def:symr-permutation-module
:::

$S_n$ doldurmalar üzerinde geçişli olduğundan tabloitler üzerindeki etki de geçişlidir. Satırları $R_1, \dots, R_k$ olan $\{t_0\}$ tabloidinin sabitleyeni $S_\lambda$'dır. @prop:indr-induced-perm gereğince
$$ M^\lambda \cong \operatorname{Ind}_{S_\lambda}^{S_n} 1, \qquad \xi^\lambda = \operatorname{Ind}_{S_\lambda}^{S_n} 1, \qquad \dim M^\lambda = \frac{n!}{\lambda_1! \cdots \lambda_k!} . $$
@def:indr-permutation-character gereğince $\xi^\lambda(\sigma)$, $\sigma$'nın sabit bıraktığı tabloitlerin sayısıdır. Bir $(T_1, \dots, T_k)$ tabloidi ancak ve ancak bütün $i$'ler için $\sigma(T_i) = T_i$ ise, yani her $T_i$, $\sigma$'nın devirlerinin bir birleşimi ise sabit kalır. Demek ki $\xi^\lambda(\sigma)$, $\sigma$'nın devirlerini, $i$ satırındaki devirlerin toplam uzunluğu $\lambda_i$ olacak biçimde $k$ satıra koyma yollarının sayısıdır.

Üç durum tanıdıktır. Şekli $(n)$ olan bir tabloidin tek bir satırı vardır, dolayısıyla $M^{(n)}$ aşikâr temsildir. Şekli $(n - 1, 1)$ olan bir tabloidi ikinci satırındaki sayı belirler, dolayısıyla $M^{(n - 1, 1)}$, $\mathbb{C}^n$ permütasyon temsilidir ve $\xi^{(n - 1, 1)}$ sabit noktaların sayısıdır. Şekli $(1^n)$ olan bir tabloit bir doldurmadır, dolayısıyla $M^{(1^n)}$ düzenli temsildir.

$\lambda = (2, 2)$'yi ve $S_4$'ün $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$ ve $(1\ 2\ 3\ 4)$ sınıflarını alın. $(1\ 2)$'nin devirleri $\{1, 2\}$, $\{3\}$ ve $\{4\}$'tür. Bunlar uzunluğu $2$ olan iki satıra, $\{1, 2\}$ üstte ya da altta olmak üzere, $2$ yolla yerleşir. $(1\ 2)(3\ 4)$ elemanı da $2$ verir, $(3, 1)$ ve $(4)$ devir tipleri ise $0$ verir. Demek ki
$$ \xi^{(2, 2)} = 6, 2, 2, 0, 0 . $$
@sec:ctab-opening kısmının tablosuyla $\langle \xi^{(2, 2)}, 1 \rangle = (6 + 12 + 6)/24 = 1$, $\langle \xi^{(2, 2)}, \chi_3 \rangle = (18 + 12 - 6)/24 = 1$, $\langle \xi^{(2, 2)}, \chi_2 \rangle = (12 + 12)/24 = 1$ olur, öteki iki iç çarpım ise $0$'dır. Demek ki $\xi^{(2, 2)} = 1 + \chi_3 + \chi_2$'dir ve derecelerin toplamı $6$'dır.

::: algorithm alg:symr-young-character (Bir Young permütasyon modülünün karakteri)
Girdi: $n$'nin $\mu$ ve $\rho$ bölüntüleri. Çıktı: $\xi^\mu$'nün, devir tipi $\rho$ olan bir permütasyondaki değeri.

1. $r$ satırına $\mu_r$ kadar yer verin.
2. Uzunlukları $\rho_1, \rho_2, \dots$ olan devirleri birer birer, yeterince yeri olan bir satıra, olanaklı bütün yollarla koyun ve o satırın yerini o uzunluk kadar azaltın.
3. Her devrin bir satır bulduğu yolları sayın.
:::

```go file=examples/A8/symmetric/symmetric.go region=young-character
room := append([]int(nil), mu...)
var count func(i int) int64
count = func(i int) int64 {
    if i == len(rho) {
        return 1
    }
    var s int64
    for r := range room {
        if room[r] >= rho[i] {
            room[r] -= rho[i]
            s += count(i + 1)
            room[r] += rho[i]
        }
    }
    return s
}
return count(0)
```

Toplam yer $n$'dir, yani devir uzunluklarının toplamıdır; dolayısıyla sonda her satır doludur. Paketin testi, $n \le 6$ olan bütün $\mu$ ve $\rho$ için sayımı, bir permütasyonun sabit bıraktığı tabloitlerle karşılaştırır.

::: check chk:symr-young-modules
1. $\dim M^{(3, 2)}$'yi ve $\xi^{(3, 2)}$'nin $(1\ 2)$'deki değerini hesaplayın.
2. $n \ge 2$ olduğunda indirgenemez bir $\chi$ karakteri için $\xi^{(n - 1, 1)} = 1 + \chi$ olduğunu gösterin.
3. $\sigma$'nın $\lambda_1$'den uzun bir devri olduğunda neden $\xi^\lambda(\sigma) = 0$'dır?
:::
