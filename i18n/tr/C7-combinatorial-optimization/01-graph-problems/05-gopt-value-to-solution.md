---
title: Değerden çözüme
source: content/C7-combinatorial-optimization/01-graph-problems/05-gopt-value-to-solution.md
source_hash: "54c51355"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yalnızca bir sayı söyleyen bir yordam

Bir şirketin, @sec:gopt-opening kısmındaki çiftler için bir yordam sattığını varsayın. Yordama 28 maliyet gönderirsiniz, o da en küçük toplamla cevap verir: 18. Çiftleri söylemez. Onları daha çok çağrıyla bulabilir misiniz?

Bunu @sec:gopt-instance kısmındaki dört kasabayla, AB 5, AC 6, AH 5, BC 5, BH 4 ve CH 9 maliyetleriyle deneyin. Yordam 10 der. Şimdi bir elemanın maliyetini 1 artırın ve yeniden sorun. Bu elemanı kullanmayan bir optimal çözüm ancak ve ancak değer 10 kalıyorsa vardır. Bu durumda yüksek maliyeti koruyun: elemana artık ihtiyaç yoktur. Öbür durumda artırmayı geri alın.

| Eleman | Çağrıdaki maliyetler (AB, AC, AH, BC, BH, CH) | Cevap | Karar |
| --- | --- | --- | --- |
| AB | 6, 6, 5, 5, 4, 9 | 10 | koruyun |
| AC | 6, 7, 5, 5, 4, 9 | 10 | koruyun |
| AH | 6, 7, 6, 5, 4, 9 | 11 | geri alın |
| BC | 6, 7, 5, 6, 4, 9 | 11 | geri alın |
| BH | 6, 7, 5, 5, 5, 9 | 10 | koruyun |
| CH | 6, 7, 5, 5, 5, 10 | 10 | koruyun |

Artırması geri alınan elemanlar AH ve BC'dir ve $\{AH, BC\}$ bir optimal çözümdür. Başlangıçta iki optimal çözüm vardı. AC'nin artırılması öbürünü, $\{AC, BH\}$'yi, yarış dışı bıraktı.

1'lik bir artırma küçük görünür. Negatif maliyetler için de, bir olurlu küme başka bir olurlu kümeyi içerdiğinde de yeterlidir.

::: algorithm alg:gopt-self-reduction (Değerden çözüme)
Girdi: bir $E = \{e_1, \dots, e_m\}$ temel kümesi, $c$ maliyetleri ve bir $V$ yordamı. $E$ üzerindeki her $c'$ maliyet fonksiyonu için $V(c')$, bir olurlu $F$ kümesinin en küçük $c'(F)$ maliyeti ya da hiçbir kümenin olurlu olmadığı mesajıdır.

1. $V(c)$'yi çağırın; hiçbir küme olurlu değilse bunu söyleyip durun; değilse $v$ cevap olsun
2. $c' = c$ ve $S = \emptyset$ olsun
3. $i = 1, \dots, m$ için:
   1. $c'(e_i)$'yi 1 artırın ve $V(c')$'yi çağırın
   2. cevap $v$ değilse $c'(e_i)$'yi 1 azaltın ve $e_i$'yi $S$'ye koyun
4. $S$'yi döndürün
:::

::: theorem thm:gopt-self-reduction (Değerden bir çözüm) {lean="none: Math3/C7/Ch01GraphProblems.lean will state it for a family of finite sets"}
@alg:gopt-self-reduction algoritması yordamı en çok $\lvert E \rvert + 1$ kez çağırır. Aile boş değilse $S$ kümesi, $c$ maliyetleri için bir optimal çözümdür. Bütün çağrılarda maliyetler $c(e)$ ile $c(e) + 1$ arasındadır ve tam sayı maliyetler tam sayı kalır.
:::

::: proof
Çağrıların sayısı ve maliyetlerin sınırları adımlardan bellidir: döngü her eleman için bir kez çalışır ve her maliyeti en çok bir kez artırır. Demek ki algoritma durur.

$c_i$, $c_0 = c$ olmak üzere, $i$. turdan sonraki $c'$ maliyetleri olsun ve $K$, artırması sonuna kadar korunan elemanların kümesi olsun. Her turdan sonra değer yine $v$'dir: değeri değiştiren bir artırma geri alınır. Demek ki $c_m(F) = v$ olan bir olurlu $F$ kümesi vardır. Şu geçerlidir:
$$
v = c_m(F) = c(F) + \lvert F \cap K \rvert \ge v + \lvert F \cap K \rvert ,
$$
çünkü $c$ maliyetleri için hiçbir olurlu kümenin maliyeti $v$'den az değildir. Dolayısıyla $F \cap K = \emptyset$ ve $c(F) = v$'dir. Demek ki $F$, $c$ için $K$'nin hiçbir elemanını kullanmayan bir optimal çözümdür.

$F$'nin, $K$ dışındaki her elemanı içerdiğini gösteririz. $e_i \notin K$ olsun ve $e_i \notin F$ olduğunu varsayın. $i$. turda yordam, $e_i$ artırılmış olarak $c_{i-1}$ maliyetleriyle çağrıldı. $F$ kümesi ne $e_i$'yi ne de $K$'nin bir elemanını içerir, dolayısıyla bu çağrıdaki maliyeti $c(F) = v$ idi. Bir artırma hiçbir olurlu kümeyi ucuzlatmaz, dolayısıyla cevap tam olarak $v$ idi. O zaman artırma korundu; bu, $e_i \notin K$ ile çelişir.

Demek ki $F = E \setminus K = S$'dir ve $S$ bir optimal çözümdür.
:::

İspat, ailenin hiçbir özelliğini kullanmaz. Başka her pozitif artırmayla da, her eleman için farklı bir artırmayla da işe yarar. En büyükleme için bir elemanın maliyetini artırmak yerine azaltın ya da bütün maliyetlerin işaretini değiştirin.

Programda döngü, algoritmanın bir kopyasıdır.

```go file=examples/C7/bruteforce/selfreduction.go region=self-reduction
opt, ok := value(c)
if !ok {
    return nil, nil, false // the family is empty
}
answers = append(answers, opt)
for e := range c {
    c[e]++ // raise the cost of e
    v, _ := value(c)
    answers = append(answers, v)
    if v != opt { // each optimal solution that is left contains e
        c[e]--
        solution = append(solution, e)
    }
}
```

@fig:gopt-self-reduction sekiz kasaba için çalışmayı gösterir. İlk çağrı ile döngünün 28 çağrısı toplam 29 çağrıdır. En iyi AB, CF, DG ve EH çiftleri ilk artırmada elenir ve AH, BE, CF ve DG kalır.

::: figure fig:gopt-self-reduction {fig=c7-gopt-self-reduction width=0.95}
Sekiz kasabanın çiftleri için öz indirgeme. Her sütun, AB'den GH'ye alfabe sırasıyla bir çağrıdır. 18'deki bir nokta, artırmanın korunduğu anlamına gelir. 19'daki bir kare, geri alındığı anlamına gelir. Bu, AH, BE, CF ve DG çiftleri için olur ve çözüm bunlardır.
:::

## Teorem ne verir

Bir problemin değeri için polinom zamanlı bir algoritma varsa, çözümü için de vardır. $\lvert E \rvert + 1$ çağrı, en çok 1 daha büyük olan maliyetler alır. Tam sayı bir maliyetin büyüklüğü en çok bir bit artar, bir kesrin büyüklüğü ise en çok yaklaşık iki katına çıkar. Uygulamada doğrudan bir algoritma daha iyidir, çünkü 29 çalışma gerektirmez.

Bir adım daha geriye gidebiliriz. Bir yordam yalnızca “Maliyeti en çok $t$ olan bir olurlu küme var mıdır?” sorusunu cevaplasın ve maliyetler tam sayı olsun. $C = \sum_{e} \lvert c(e) \rvert$ olsun. Her olurlu kümenin maliyeti $-C$ ile $C$ arasındadır. Önce $t = C$ ile sorun. Cevap “hayır” ise aile boştur. Aksi hâlde bir ikili arama değeri, $-C$'den $C$'ye kadar olan $2C + 1$ tam sayı arasında, en çok $\log_2(2C + 1) + 1$ çağrı daha yaparak bulur. Bu sayı en çok girdinin büyüklüğünün bir polinomudur, ama maliyetlerin uzunluğuyla büyür. Demek ki “evet” ve “hayır” üzerinden geçen yol, güçlü polinom zamanlı değil, polinom zamanlı bir algoritma verir.

D12'de aynı düşünce klikler için vardır (@thm:npc-search-decision). Orada bir köşe çizgeden çıkar, burada bir maliyet yükselir. Bir elemanı silmek örneğin türünü değiştirebilir. Örneğin eşleştirme yordamı, tam bir çizge isteyebilir. Bir artırma çizgeyi olduğu gibi bırakır.

::: pitfall pit:gopt-special-costs (Yordam artırılmış maliyetleri kabul etmelidir)
Tur için bir yordam yalnızca üçgen eşitsizliğini sağlayan uzaklıklarla ya da yalnızca düzlemdeki noktaların uzaklıklarıyla çalışıyor olabilir. Artırılmış maliyetler böyle bir koşulu bozabilir. O zaman @thm:gopt-self-reduction hiçbir şey söylemez. Uzaklıkları 1, 1 ve 2 olan üç kasaba alın. Son uzaklık artırıldıktan sonra üçüncü kasaba üzerinden giden yol, doğrudan uzaklıktan kısadır.
:::

::: check chk:gopt-value-to-solution
1. @alg:gopt-self-reduction algoritmasını dört kasaba için AH, BC, AC, BH, AB, CH sırasıyla çalıştırın. Hangi çözümü elde edersiniz?
2. Olurlu kümeler $\emptyset$, $\{e\}$ ve $\{e, f\}$ olsun; $c(e) = 0$ ve $c(f) = 0$ olsun. Algoritma ne döndürür?
3. İspat neden yordamın yalnızca $c$ için değil, artırılmış maliyetler için de cevaplarına ihtiyaç duyar?
:::
