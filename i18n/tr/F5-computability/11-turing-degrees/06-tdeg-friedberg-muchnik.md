---
title: Öncelik yöntemi
source: content/F5-computability/11-turing-degrees/06-tdeg-friedberg-muchnik.md
source_hash: "2d8cbbe1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kleene ve Post'un kümeleri her adımda $\emptyset'$ kümesine ihtiyaç duyar. $A$ ve $B$ kümelerini h.s. yapmak için inşa, her aşamada o ana kadar hesapladıklarıyla karar vermelidir ve bir sayıyı bir kez koyduktan sonra bir daha çıkaramaz. Friedberg [@friedberg1957] ve Muchnik [@muchnik1956] bunun nasıl yapılacağını birbirinden bağımsız olarak buldular.

::: theorem thm:tdeg-friedberg-muchnik (Friedberg ve Muchnik) {lean="none: the proof uses the priority method, and it is long"}
$A \not\le_T B$ ve $B \not\le_T A$ olacak şekilde h.s. $A$ ve $B$ kümeleri vardır. Yani $\mathbf{0} < \deg(A) < \mathbf{0}'$ olur ve bu, Post problemini yanıtlar.
:::

::: definition def:tdeg-requirement (Gereksinimler ve öncelik) {lean="none: this library has no constructions by the priority method yet"}
*Gereksinimler* şunlardır: $R_{2e}$: $\chi_A \ne \varphi^B_e$ ve $R_{2e + 1}$: $\chi_B \ne \varphi^A_e$, burada $e \in \mathbb{N}$. $i < j$ ise $R_i$'nin önceliği $R_j$'ninkinden *daha yüksektir*. Aşağıdaki inşada $R_i$ bir *tanık* $x_i$ tutar. Bu, $R_i$'nin $\chi \ne \varphi$ olmasını sağlamaya çalıştığı bir sayıdır. $R_i$ harekete geçtiğinde $r_i$ *kısıtını* kaydeder. Bu, çalışmasının kullanımıdır. Bir gereksinim tanığını kaybettiğinde *sıfırlanır*. Harekete geçtikten sonra sıfırlanırsa *zarar görür*.
:::

Gereksinimler arasındaki çatışmaları bir öncelik sırasıyla çözen inşaya **öncelik yöntemi** (priority method) denir. @fig:tdeg-requirements içindeki resim ilk gereksinimleri listeler.

::: figure fig:tdeg-requirements {fig=f5-tdeg-requirements width=0.95}
Soldan sağa öncelik sırasıyla ilk sekiz gereksinim. Her biri bir kümeyi kâhini olarak okur ve tanığını öbür kümeye koyabilir. $R_i$ yalnızca sağındaki gereksinimlere zarar verebilir.
:::

$\varphi^{Y}_e(x)[s]$, $e$ kâhinli programının $Y$ kâhiniyle $x$ üzerindeki en çok $s$ adımlık çalışmasını göstersin. Çift sayı olan $i = 2e$ için $R_i$'nin *kendi* kümesi $A$, kâhin kümesi $B$'dir. Tek sayı olan $i = 2e + 1$ için bunlar $B$ ve $A$'dır. Bir sayı en az $1$ ise ve o aşamaya kadar kullanılan her sayıdan büyükse o aşamada *tazedir*. Kullanılan sayılar her tanık, $A$ ya da $B$'nin her elemanı ve her kısıttır.

::: algorithm alg:tdeg-friedberg-muchnik (Friedberg-Muchnik inşası)
Başlangıçta $A_0 = B_0 = \emptyset$ olur ve hiçbir gereksinimin tanığı yoktur. $s = 1, 2, \dots$ aşamasında:

1. $i < s$ olan ve tanığı bulunmayan her $R_i$ taze bir tanık alır.
2. $i < s$ ise, $R_i$ tanığı $x_i$'yi aldığından beri harekete geçmediyse ve $\varphi^{Y}_e(x_i)[s]$ durup çıktı olarak $0$ veriyorsa, $R_i$ *ilgi ister*. Burada $e = \lfloor i / 2 \rfloor$ ve $Y$, $R_i$'nin bu aşamadaki kâhin kümesidir.
3. İlgi isteyen bir $R_i$ varsa, böyle $i$'lerin en küçüğünü alın. $x_i$'yi $R_i$'nin kendi kümesine koyun, $r_i$'yi çalışmanın kullanımı olarak belirleyin ve $j > i$ olan her $R_j$'yi sıfırlayın.

$A$, $A_s$ kümelerinin birleşimi; $B$ ise $B_s$ kümelerinin birleşimidir.
:::

```go file=examples/F5/priority/priority.go region=act
own, oracle := sets[i%2], sets[1-i%2]
r := hier.Run(opp[i/2], func(y int) bool { return oracle[y] }, s, wit[i])
if !r.Halted || r.Out != 0 {
    continue // R_i does not require attention
}
own[wit[i]] = true // now χ(x) = 1 ≠ 0 = φ(x) for x = wit[i]
ev := Event{Stage: s, Req: i, X: wit[i], Use: Use(r)}
fresh = max(fresh, ev.Use) // later witnesses lie above the use
// initialize the lower requirements
for j := i + 1; j < n; j++ {
    if run.Acted[j] {
        ev.Injured = append(ev.Injured, j) // R_j is injured
    }
    wit[j], run.Acted[j] = 0, false
}
```

$R_i$'nin bir eylemi $\varphi^Y_e(x_i) = 0$ hesaplamasını korur. Alt gereksinimlerin sonraki tüm tanıkları tazedir, bu yüzden $r_i$'nin üstünde kalırlar ve $Y$'ye $r_i$'nin altında bir sayıyı yalnızca daha yüksek bir gereksinim koyabilir. $A$ ya da $B$'ye giren bir sayı, gereksinimi zarar görse bile orada kalır. Her gereksinimin yalnızca sonlu kez zarar gördüğü bir öncelik inşası **sonlu zarar** (finite injury) kullanır ve sıradaki sonuç bu inşanın böyle olduğunu gösterir.

::: proposition prop:tdeg-finite-injury (Sonlu zarar) {lean="none: this library has no constructions by the priority method yet"}
Her $i$ için $R_i$ yalnızca sonlu sayıda aşamada harekete geçer, yalnızca sonlu sayıda aşamada sıfırlanır ve sağlanır.
:::

::: proof
$i$ üzerinde tümevarımla her $i$ için şunu gösteririz: $R_i$ yalnızca sonlu sayıda aşamada harekete geçer. $i \ge 0$ olsun ve bunun her $j < i$ için doğru olduğunu varsayalım. $i = 0$ için böyle bir $j$ yoktur. Sonrasında $j < i$ olan hiçbir $R_j$'nin harekete geçmediği bir $s_0 > i$ aşaması alalım. $R_i$ yalnızca $j < i$ olan bir $R_j$ harekete geçtiğinde sıfırlanır, bu yüzden $s_0$'dan sonra sıfırlanmaz. Böylece $s_0 + 1$ aşamasından itibaren tek bir $x$ tanığı tutar, en çok bir kez daha harekete geçer ve sonlu kez harekete geçmiş olur. Sonlu kez de sıfırlanır.

Şimdi $i = 2e$ olsun ve son tanığı $x$ olsun. $i$'nin tek sayı olduğu durum aynıdır. $x$ son tanık olduğundan, $R_i$ $x$'i aldıktan sonra $j < i$ olan hiçbir $R_j$ harekete geçmez. Tanıklar taze olduğundan her sayı yalnızca bir gereksinimin tanığıdır.

*Durum 1: $R_i$, $x$ ile harekete geçer*; bunu $s_1$ aşamasında, $r$ kullanımıyla yapar. O zaman $x \in A$ olur ve $\varphi^{B_{s_1}}_e(x) = 0$ olur. $s_1$'den sonra $B$'ye giren sayılar, $s_1$'den sonra seçilmiş $j > i$ olan $R_j$ gereksinimlerinin tanıklarıdır, bu yüzden tazedirler ve $r$'den büyüktürler. Böylece $B$ ile $B_{s_1}$, $r$'nin altında aynıdır ve @prop:ahier-use gereğince $\varphi^B_e(x) = 0 \ne 1 = \chi_A(x)$ olur.

*Durum 2: $R_i$ hiçbir zaman $x$ ile harekete geçmez.* O zaman $x \notin A$ olur, yani $\chi_A(x) = 0$. $\varphi^B_e(x) = 0$ olduğunu varsayalım. Çalışması sonlu sayıda soru sorar ve yeterince büyük her $s$ için $B_s$, bu sorularda $B$ ile aynıdır. Bu yüzden yeterince büyük her $s$ için $\varphi^{B_s}_e(x)[s]$ durur ve çıktı $0$ olur, yani $R_i$ ilgi ister. Yeterince büyük $s$ için $j < i$ olan hiçbir $R_j$ ilgi istemez. Aksi hâlde ilgi isteyen en küçük gereksinim, yani $s$ aşamasında harekete geçen tek gereksinim, $k < i$ olan bir $R_k$ olurdu. O zaman $R_i$, $x$ ile harekete geçer ve bu bir çelişkidir. Dolayısıyla $\varphi^B_e(x)$ tanımsızdır ya da $0$ değildir ve her iki durumda da $\varphi^B_e(x) \ne \chi_A(x)$ olur.
:::

::: proof (@thm:tdeg-friedberg-muchnik ispatı)
Tüm çalışmalar $s$ adımdan sonra durduğundan her aşama sonlu bir hesaplamadır. Bu yüzden $A$ ve $B$ h.s. kümelerdir. @prop:tdeg-finite-injury gereğince her gereksinim sağlanır, yani her $e$ için $\chi_A \ne \varphi^B_e$ ve $\chi_B \ne \varphi^A_e$ olur. Böylece $A \not\le_T B$ ve $B \not\le_T A$ olur. $A$ karar verilebilir olsaydı $A \le_T B$ olurdu. $K \le_T A$ olsaydı, $B$ h.s. olduğundan $B \le_T K \le_T A$ olurdu. İkisi de yanlıştır, bu yüzden $\mathbf{0} < \deg(A) < \mathbf{0}'$ olur.
:::

## Bir çalışma

`FriedbergMuchnik`, $\varphi_0, \dots, \varphi_3$ yerine `Opponents` içindeki dört programı kullanarak inşayı çalıştırır, yani $R_0, \dots, R_7$ gereksinimleriyle. @fig:tdeg-run içindeki resim $12$ aşamayı, @fig:tdeg-injury içindeki resim her tanığın ömrünü gösterir.

- $1$ ve $2$. aşamalar: $R_0$ tanık olarak $1$'i, $R_1$ ise $2$'yi alır. Bunlar en küçük taze sayılardır, çünkü taze sayılar en az $1$'dir. `Wait`, boş kâhinde hiçbir eleman bulamaz ve durmaz.
- $3$ ve $4$. aşamalar: `Zero` hemen durur, bu yüzden $R_2$ tanığı $3$'ü $A$'ya, $R_3$ ise $4$'ü $B$'ye koyar, kullanım $0$'dır.
- $5$. aşama: `Wait`, $2$ üzerinde $A = \{ 3 \}$ kâhiniyle $2$ ve $3$'ü sorar ve durur. $R_1$, $2$'yi $4$ kısıtıyla $B$'ye koyar ve $R_2$ ile $R_3$'e zarar verir. $3$ ve $4$ sayıları $A$ ve $B$'de kalır.
- $6$. aşama: `Wait`, $1$ üzerinde $B = \{ 2, 4 \}$ ile $3$ kullanımıyla durur. $R_0$, $1$'i $4$ kısıtının altında $A$'ya koyar ve $R_1$'e zarar verir.
- $7$'den $10$'a kadar olan aşamalar: $R_2$ tanık $11$ ile, $R_1$ tanık $10$ ve kullanım $12$ ile harekete geçer ve bu $R_2$'ye yeniden zarar verir. Sonra $R_2$ tanık $21$ ile, $R_3$ tanık $27$ ile harekete geçer.

`NextIn`, $y \ge x \ge 1$ olan bir sayı verir, asla $0$ vermez, bu yüzden $R_4$ ve $R_5$ hiç harekete geçmez. Bunlar, tanıkları kümenin dışında kaldığı için sağlanır. `Loop` hiç durmaz, bu yüzden $R_6$ ve $R_7$ de hiç harekete geçmez. Sonunda $A = \{ 1, 3, 11, 21 \}$ ve $B = \{ 2, 4, 10, 27 \}$ olur. $R_1$ bir kez, $R_2$ iki kez, $R_3$ bir kez zarar görür.

::: figure fig:tdeg-run {fig=f5-tdeg-run width=1.0}
`FriedbergMuchnik` fonksiyonunun `Opponents` karşısında $12$ aşamalık çalışması. Her satır, bir eylemin olduğu bir aşamadır: harekete geçen gereksinim, $A$ ya da $B$'ye koyduğu sayı ve çalışmasının kullanımı. Son sütun, zarar verdiği gereksinimleri listeler.
:::

::: figure fig:tdeg-injury {fig=f5-tdeg-injury width=1.0}
Aynı çalışma bir zaman çizgisi olarak, $R_0, \dots, R_3$ için birer satırla. Bir çubuk bir tanığın ne kadar tutulduğunu, bir nokta bir eylemi, bir çarpı bir zararı gösterir. $R_2$'nin sonda tuttuğu tanık, onun dördüncü tanığıdır.
:::

::: check chk:tdeg-friedberg-muchnik
1. $6$. aşamada `Wait`'in $2$ üzerindeki çalışması, yeni $A = \{ 1, 3 \}$ ile hâlâ $0$ verir. $R_1$ buna rağmen neden sıfırlanır?
2. $R_i$'nin tanığı neden taze olmalıdır, $A$'nın dışındaki herhangi bir sayı neden olmaz?
3. Hangi gereksinim hiçbir zaman zarar görmez?
:::
