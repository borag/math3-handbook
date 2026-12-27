---
title: Δ-sistemlerini ve kayıp kardinalleri hesaplamak
source: content/F9-forcing/07-chain-conditions/09-pcar-computing.md
source_hash: "0f75e10b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün iki parçası bir programa verilebilir. Δ-sistemi lemmasının ispatı, sonlu ailelerde de işleyen bir yöntemdir. @prop:pcar-collapse ise bir çökertmenin $M$'nin hangi kardinallerini ortadan kaldırdığını ve ötekilerin hangi yeni adları aldığını söyleyen bir kuraldır. Programlar `examples/F9/chains` içindedir.

## Bulucu

@thm:pcar-delta-system ispatının son adımları üç seçim kullanır: bir $\gamma$ sınırı, $\gamma$'nın altında bir $R$ kökü ve sonra $\gamma$'dan başlayan parçalarının ortak noktası olmayan kümeler. Sonlu bir ailede bize $\gamma$'yı verecek Fodor lemması yoktur. Bütün $\gamma$'ları deneriz.

::: algorithm alg:pcar-delta (Bir Δ-sistemi bulmak)
Girdi: doğal sayılardan oluşan sonlu kümelerin sonlu bir $(A_i)_{i < n}$ ailesi. Çıktı: indislerden oluşan bir $J$ kümesi ve bir $R$ kümesi; öyle ki $(A_i)_{i \in J}$, kökü $R$ olan bir Δ-sistemidir.

1. İndisleri $A_i$'nin en büyük elemanına göre sıralayın.
2. $0$'dan ailedeki en büyük sayının bir fazlasına kadar her $\gamma$ için:
   1. $A_i$ kümelerini, bir grup içinde $A_i \cap \gamma$ aynı $R$ kümesi olacak şekilde gruplara ayırın;
   2. her grupta kümeleri sıralarıyla gözden geçirin ve $A_i \setminus \gamma$ kümesinin, daha önce alınmış $A_j \setminus \gamma$ kümeleriyle ortak noktası yoksa $A_i$'yi alın.
3. Bulunan en büyük topluluğu ve onun $R$'sini verin.
:::

Çıktı bir Δ-sistemidir. $A_i$ ve $A_j$'nin her ikisi de aynı grupta alınmışsa $A_i \cap A_j \cap \gamma = R$ olur ve $A_i$ ile $A_j$'nin $\gamma$'dan başlayarak ortak noktası yoktur. Demek ki $A_i \cap A_j = R$. Programda `lower` ve `upper` bir kümenin iki parçasıdır.

```go file=examples/F9/chains/delta.go region=find
for gamma := 0; gamma <= top+1; gamma++ {
    groups := map[string]*System{} // one system for each root below gamma
    used := map[string]map[int]bool{}
    for _, i := range order { // by the largest element
        lower, upper := split(family[i], gamma)
        key := fmt.Sprint(lower)
        if groups[key] == nil {
            groups[key], used[key] = &System{Root: lower}, map[int]bool{}
        }
        if meets(upper, used[key]) {
            continue
        }
        for _, x := range upper {
            used[key][x] = true
        }
        groups[key].Members = append(groups[key].Members, i)
    }
    best = larger(best, groups)
}
```

::: example ex:pcar-finder (Sekiz küme)
$\{0, 2, 5\}$, $\{1, 3, 5\}$, $\{0, 2, 6\}$, $\{0, 4, 7\}$, $\{0, 2, 8\}$, $\{1, 2, 9\}$, $\{0, 2, 6, 11\}$ ve $\{0, 2, 10\}$ kümelerini alın. $\gamma = 3$ için $R = \{0, 2\}$ grubunda beş küme vardır ve bunların üst parçaları $\{5\}$, $\{6\}$, $\{8\}$, $\{10\}$ ve $\{6, 11\}$ kümeleridir. İlk dördü alınır, $\{6, 11\}$ ise alınmaz, çünkü $6$'yı içerir. Başka hiçbir $\gamma$ daha fazlasını vermez. Sonuç, kökü $\{0, 2\}$ olan şu sistemdir: $\{0, 2, 5\}$, $\{0, 2, 6\}$, $\{0, 2, 8\}$, $\{0, 2, 10\}$.
:::

Bulucu her zaman en büyük Δ-sistemini vermez. Yalnızca kümelerin ilk elemanlarından oluşan kökleri bulur. Sonsuz durumun ispatında aynı kısıtlamanın bir zararı yoktur, çünkü Fodor lemması bu türden büyük bir sistem bulur. Küçük aileler için tam bir arama yapılabilir. Aşağıdaki tablo, $\{0, \dots, 19\}$ kümesinin birbirinden farklı 3 elemanlı alt kümelerinden oluşan ve bir rastgele sayı üretecinin yaptığı bir listedeki ilk $n$ küme için ikisini karşılaştırır.

| $n$ | bulunan üye sayısı | en büyük bir Δ-sisteminin üye sayısı |
| --- | --- | --- |
| 10 | 4 | 4 |
| 20 | 4 | 6 |
| 40 | 5 | 6 |
| 80 | 6 | 9 |

Sayılar yavaş büyür. Bu, lemmanın sonlu yüzüdür: verilen büyüklükte bir Δ-sisteminin ortaya çıkmak zorunda olması için ailenin çok sayıda üyesi olması gerekir. Sonsuz $\theta$ için aile ile Δ-sistemi aynı büyüklükte olabilir.

## Kardinallerin tablosu

GCH $M$'de doğru olsun. Program $\aleph_{\omega \cdot a + b}$ kardinalini, doğal sayılardan oluşan $(a, b)$ ikilisi olarak saklar. $\operatorname{Fn}(\aleph_k, \lambda, \aleph_k)$ çökertmesi için $\rho = \lambda^{<\aleph_k}$ değerini @eq:pcar-gch-collapse ile hesaplar. Bu aralıkta tekil kardinaller, $a \ge 1$ olmak üzere $\aleph_{\omega \cdot a}$ kardinalleridir ve kofinaliteleri $\omega$'dır.

```go file=examples/F9/chains/cardinals.go region=collapse
singular := lambda.Limit > 0 && lambda.Finite == 0
if singular && k > 0 { // cf(lambda) = omega < aleph_k
    return Gap{k, lambda.Next()}
}
return Gap{k, lambda}
```

$\aleph_k$'den büyük ve en çok $\rho$ olan kardinaller ortadan kalkar. Boşluktan sonraki ilk kardinal $\aleph_{k + 1}$, bir sonraki $\aleph_{k + 2}$ olur ve bu böyle sürer. Sonlu bir $b$ ile $\rho = \aleph_b$ ise $\aleph_\omega$'dan başlayarak adlar değişmez: $1 + \omega = \omega$ eşitliğinde olduğu gibi, limit kaymayı yutar.

| $M$'nin kardinali | $\aleph_0$ | $\aleph_1$ | $\aleph_2$ | $\aleph_3$ | $\aleph_4$ | $\aleph_\omega$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 2}$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\operatorname{Fn}(\omega, \omega_1)$ | $\aleph_0$ | kayıp | $\aleph_1$ | $\aleph_2$ | $\aleph_3$ | $\aleph_\omega$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 2}$ |
| $\operatorname{Fn}(\omega_1, \omega_3, \omega_1)$ | $\aleph_0$ | $\aleph_1$ | kayıp | kayıp | $\aleph_2$ | $\aleph_\omega$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 2}$ |
| $\operatorname{Fn}(\omega, \omega_\omega)$ | $\aleph_0$ | kayıp | kayıp | kayıp | kayıp | kayıp | $\aleph_1$ | $\aleph_2$ |
| $\operatorname{Fn}(\omega_1, \omega_\omega, \omega_1)$ | $\aleph_0$ | $\aleph_1$ | kayıp | kayıp | kayıp | kayıp | kayıp | $\aleph_2$ |

Her hücrede kardinalin $M[G]$ içindeki adı yazar ya da kardinalin kayıp olduğu belirtilir. İlk satır @ex:pcar-collapse-omega-one, öteki satırlar @ex:pcar-collapse-table örneğidir. @ex:pcar-lost modelinin üzerinde $\operatorname{Fn}(\omega_3 \times \omega_1, 2, \omega_1)$ için program, girdi olarak $\aleph_1$'den $2^{\aleph_0} = \aleph_2$'ye kadar olan boşluğu alır. $\aleph_2$'yi ortadan kaldırır ve $\aleph_3$'ün adını $\aleph_2$ olarak değiştirir.

::: check chk:pcar-computing
1. @alg:pcar-delta algoritmasını $\{0, 1\}$, $\{0, 2\}$, $\{1, 2\}$, $\{0, 3\}$ üzerinde elle çalıştırın. En büyük sistemi hangi $\gamma$ verir?
2. $\{0, 9\}$, $\{1, 9\}$, $\{2, 9\}$ ailesinde bulucunun kaçırdığı üç üyeli bir Δ-sistemi verin ya da bulucunun böyle bir sistem bulduğunu gösterin.
3. Tabloya $\operatorname{Fn}(\omega_2, \omega_{\omega + 1}, \omega_2)$ satırını ekleyin.
:::
