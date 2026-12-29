---
title: İtme ve yeniden etiketleme
source: content/C7-combinatorial-optimization/04-flows-cuts/03-fcut-push-relabel.md
source_hash: "a7f3e193"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

D12'nin algoritmaları $s$'den $t$'ye bütün bir yol arar, sonra onun boyunca akış gönderir. Burada başka bir resim var. Ağa $s$'den olabildiğince çok su dökün. Her köşe bir yükseklikte durur ve su yaylar boyunca yalnızca aşağı akar. Bir köşede su varsa ve aşağı inen yolu yoksa onu biraz kaldırın. Sonunda su $t$'ye ulaşmış ya da $s$'ye geri akmıştır. Hiçbir adım, bir köşeden komşularına kadar olandan daha uzağa bakmaz.

## Ön akışlar ve yükseklikler

::: definition def:fcut-preflow (Ön akış ve yükseklik fonksiyonu)
$s \ne t$, $u \ge 0$ sonlu kapasiteleri olan bir $D$ yönlü çizgesinin köşeleri olsun. Bir *ön akış*, yaylar üzerinde $0 \le f \le u$ olan ve her $v \ne s$ için $\operatorname{ex}_f(v) \ge 0$ sağlayan bir $f$ fonksiyonudur. $\operatorname{ex}_f(v) > 0$ olan bir $v \ne s, t$ köşesi *etkindir*. $f$ için bir *yükseklik fonksiyonu*, $V$'den negatif olmayan tam sayılara giden, $h(s) = n$, $h(t) = 0$ ve şu koşulu sağlayan bir $h$ fonksiyonudur:
$$ h(v) \le h(w) + 1 \quad \text{her } (v, w) \text{ yayı için; artık ağ: } D_f . $$ {#eq:fcut-valid}
:::

Demek ki bir ön akış, bir köşeye ondan götürdüğünden fazlasını getirebilir. Etkin köşesi olmayan bir ön akış bir akıştır. @eq:fcut-valid koşulu, artık ağın bir yayının en çok bir basamak aşağı indiğini söyler. Yukarı ise istediği kadar çıkabilir.

*Bir yükseklik fonksiyonu varsa $D_f$'de $s$'den $t$'ye yol yoktur.* Böyle bir yolun en çok $n - 1$ yayı vardır ve $n$'den 0'a inmek zorundadır. Bunun için en az $n$ yay gerekir. Demek ki algoritma sertifikayı baştan beri elinde tutar ve ön akışı bir akış yapmak için çalışır. Ford ve Fulkerson'ın algoritması tersini yapar. Elinde her zaman bir akış vardır ve sertifikayı sonda elde eder.

::: algorithm alg:fcut-push-relabel (İtme ve yeniden etiketleme) {lean="none: checked by the Go tests"}
Girdi: ilmeksiz ve $u \ge 0$ sonlu kapasiteleri olan bir $D = (V, A)$ yönlü çizgesi, $s \ne t$ köşeleri.

1. $s$'den çıkan her $a$ yayı için $f(a) = u(a)$, öbür bütün yaylar için $f(a) = 0$ alın. $h(s) = n$ ve $v \ne s$ için $h(v) = 0$ alın.
2. Etkin bir köşe olduğu sürece birini seçin, ona $v$ deyin ve şunlardan birini yapın.
   - *İtme.* Artık ağın bir $e = (v, w)$ yayı için $h(v) = h(w) + 1$ ise $e$ boyunca $\min(\operatorname{ex}_f(v), \text{boşluk: } e)$ birim gönderin.
   - *Yeniden etiketleme.* Böyle bir yay yoksa, artık ağın bütün $(v, w)$ yayları üzerinden $h(v) = 1 + \min h(w)$ alın.
3. $f$'yi döndürün.
:::

Bu algoritmaya **itme-yeniden etiketleme algoritması** (push-relabel algorithm) denir. İlmekler hiçbir zaman yardım etmez, bu yüzden onları dışarıda bırakırız. Yayın boşluğunun tamamını kullanan bir itme *dolduran* bir itmedir.

::: example ex:fcut-push-run (Dokuz adım)
@sec:fcut-program kısmının başındaki ağı $u(sa) = 4$, $u(sb) = 2$, $u(ab) = 2$, $u(at) = 1$ ve $u(bt) = 3$ ile alın. Burada $n = 4$'tür. Başlangıç $sa$ ve $sb$'yi doldurur. Her zaman en uzun süredir etkin olan köşeyi alırız.

| adım | ne olur | $a$, $b$, $t$ fazlalıkları | $a$, $b$ yükseklikleri |
| --- | --- | --- | --- |
| başlangıç | $h(s) = 4$ | 4, 2, 0 | 0, 0 |
| 1 | $a$'yı yeniden etiketle | 4, 2, 0 | 1, 0 |
| 2 | $a$'dan $b$'ye 2 it | 2, 4, 0 | 1, 0 |
| 3 | $a$'dan $t$'ye 1 it | 1, 4, 1 | 1, 0 |
| 4 | $a$'yı yeniden etiketle | 1, 4, 1 | 5, 0 |
| 5 | $a$'dan $s$'ye 1 it | 0, 4, 1 | 5, 0 |
| 6 | $b$'yi yeniden etiketle | 0, 4, 1 | 5, 1 |
| 7 | $b$'den $t$'ye 3 it | 0, 1, 4 | 5, 1 |
| 8 | $b$'yi yeniden etiketle | 0, 1, 4 | 5, 5 |
| 9 | $b$'den $s$'ye 1 it | 0, 0, 4 | 5, 5 |

3\. adımdan sonra $ab$ ve $at$ yayları doludur. Artık ağda $a$'dan çıkan tek yay, 4 yüksekliğindeki $s$'ye giden ters yaydır. Bu yüzden $a$ 5'e sıçrar ve su geri akar. @fig:fcut-preflow bu anı gösterir. Sondaki akışın değeri 4'tür. 4 ve 5 yüksekliklerindeki köşeler $\{s, a, b\}$ kümesini oluşturur ve bu, en küçük kesimdir.
:::

::: figure fig:fcut-preflow {fig=c7-fcut-preflow width=0.95}
@ex:fcut-push-run içindeki çalışma, 4. adımdan önce ve sonra. Bir köşenin düşey konumu yüksekliğidir ve bir köşedeki dairenin içindeki sayı fazlalığıdır. Oklar, boşluklarıyla birlikte artık ağın yaylarıdır. Solda: $a$'dan aşağı inen ok yoktur. Sağda: $a$'nın yüksekliği 5'tir ve bir birim $s$'ye akabilir. Hiçbir ok bir basamaktan fazla inmez.
:::

## Neden durur ve ne kadar hızlıdır

::: theorem thm:fcut-push-relabel (Goldberg ve Tarjan) {lean="none: Mathlib has no network flows; checked by the Go tests"}
$D$'nin $n$ köşesi ve $m \ge 1$ yayı olsun. Bütün sonlu gerçek kapasiteler ve etkin köşelerin her seçimi için @alg:fcut-push-relabel bir en büyük akışla durur. $2n^2$'den az yeniden etiketleme, en çok $2nm$ dolduran itme ve en çok $2n^2 + 4n^2m$ başka itme yapar. Artık ağın yaylarının listeleriyle $O(n^2 m)$ adım gerektirir; burada bir adım, bir aritmetik işlem, bir karşılaştırma ya da bir listenin bir elemanına bir bakıştır.
:::

::: proof
*Değişmezler.* Her an $f$ bir ön akıştır ve $h$, $f$ için bir yükseklik fonksiyonudur. Başta bu doğrudur: $s$'den çıkan yaylar dolu ve $s$'ye giren yaylar boş olduğundan artık ağın hiçbir yayı $s$'den çıkmaz. Öbür bütün köşelerin yüksekliği 0'dır. $(v, w)$ boyunca bir itme en çok $v$'nin fazlalığını gönderir, dolayısıyla fazlalık negatif olmaz. İtme, artık ağın $(w, v)$ yayını oluşturabilir ve bu yay yukarı çıkar. Yeniden etiketleme yalnızca artık ağın bütün $(v, w)$ yayları için $h(v) \le h(w)$ ise olur. Demek ki $h(v)$ en az 1 artar. Yeni yükseklik, $v$'den çıkan yaylar için @eq:fcut-valid koşulunu sağlar; $v$'ye giren yaylar için ise yalnızca yararlıdır. $s$ ve $t$'nin yükseklikleri hiç değişmez.

*Su her zaman geri gidebilir.* $v \ne s$ için $\operatorname{ex}_f(v) > 0$ olsun ve $R$, $v$'nin $D_f$'de ulaştığı köşelerin kümesi olsun. $s \in R$ olduğunu iddia ediyoruz. Öyle olmadığını varsayın. Artık ağın hiçbir yayı $R$'den çıkmaz, dolayısıyla $R$'ye giren her $a$ yayı için $f(a) = 0$ olur. Fazlalıkları $R$ üzerinden toplayın. $R$'nin içindeki yaylar birbirini götürür ve
$$ \sum_{w \in R} \operatorname{ex}_f(w) = f(\delta^-(R)) - f(\delta^+(R)) \le 0 . $$
Ama $R$'nin bütün köşelerinin fazlalığı negatif değildir ve $v$'ninki pozitiftir. Bu bir çelişkidir. Demek ki $D_f$'de $v$'den $s$'ye bir yol vardır. Özel olarak, artık ağda etkin bir köşeden çıkan bir yay vardır ve yeniden etiketleme adımındaki minimum vardır.

*Yeniden etiketlemeler.* $v$ yeniden etiketlenirken etkindir. $v$'den $s$'ye giden yolun en çok $n - 1$ yayı vardır ve her biri en çok 1 iner. Demek ki $h(v) \le h(s) + n - 1 = 2n - 1$'dir. Yükseklikler yalnızca artar. $n - 2$ iç köşenin her biri en çok $2n - 1$ kez yeniden etiketlenir ve bu, toplamda $2n^2$'den azdır.

*Dolduran itmeler.* $e = (v, w)$ bir ileri ya da ters yay olsun. $e$ boyunca dolduran bir itmeden sonra, öbür yönde bir itme olana kadar $e$'de boşluk yoktur. O itme için $h(w) = h(v) + 1$ gerekir. $e$ boyunca sonraki itme için yeniden $h(v) = h(w) + 1$ gerekir. Demek ki $e$ boyunca iki dolduran itme arasında $v$'nin yüksekliği en az 2 artar. $v$'den yapılan her itmede bu yükseklik 1 ile $2n - 1$ arasındadır (uçlar dâhil), dolayısıyla $e$ boyunca en çok $n$ dolduran itme vardır. $2m$ ileri ve ters yay vardır, dolayısıyla toplamda en çok $2nm$ dolduran itme vardır.

*Başka itmeler.* $\Phi$, bütün etkin köşelerin yüksekliklerinin toplamı olsun. Başta $\Phi = 0$'dır ve her zaman $\Phi \ge 0$'dır. $v$'den $w$'ye dolduran olmayan bir itme, $v$'nin bütün fazlalığını alır. Demek ki $v$ etkin olmaktan çıkar ve belki yüksekliği $h(v) - 1$ olan $w$ etkin olur. Dolayısıyla $\Phi$ en az 1 azalır. Dolduran bir itme $\Phi$'yi en çok $2n - 1$ artırır, çünkü en çok bir yeni köşe etkin olur. Bütün yeniden etiketlemeler birlikte $\Phi$'yi en çok $(n - 2)(2n - 1) \le 2n^2$ artırır. Azalan şey daha önce artmış olmalıdır. Demek ki en çok $2n^2 + (2n - 1) \cdot 2nm \le 2n^2 + 4n^2m$ başka itme vardır.

*Sonuç.* Üç sayı da sonludur, dolayısıyla algoritma durur. O zaman hiçbir köşe etkin değildir ve $f$ bir akıştır. Bir yükseklik fonksiyonu var olduğundan $D_f$'de $s$'den $t$'ye yol yoktur ve @thm:flw-max-flow-min-cut gereğince $f$ bir en büyük akıştır.

*Adımlar.* Her $v$ köşesi için, $v$'den başlayan ileri ve ters yayların bir listesini, birinin yanında bir işaretle tutun. $v$'yi ele almak için işaretli yaya bakın. Bir itmeye izin veriyorsa itin. Vermiyorsa işareti sonraki yaya taşıyın. Listenin sonunda $v$'yi yeniden etiketleyin ve işareti ilk yaya geri koyun. İşaretin geçtiği bir yay, $v$'nin bir sonraki yeniden etiketlenmesine kadar işe yaramaz. Böyle bir yayın boşluğu yoktu ya da yay aşağı inmiyordu. Boşluk yalnızca $w$'den $v$'ye bir itmeyle geri gelir ve o zaman $w$, $v$'nin üstündedir. $v$ yerinde kaldığı sürece de, aşağı inmeyen bir yay aşağı inmeye başlayamaz, çünkü yükseklikler yalnızca artar. Demek ki işaret olası her itmeyi bulur. İşaret her listeden en çok $2n$ kez geçer ve bir yeniden etiketleme listeyi bir kez daha okur. Bütün listelerin birlikte $2m$ elemanı vardır. Bu $O(nm)$'dir ve her itmenin maliyeti $O(1)$'dir. Dolduran olmayan itmeler baskındır: $O(n^2 m)$.
:::

Etkin bir $v$ köşesi için Go'daki döngü aşağıdadır. `next[v]` sayısı işarettir.

```go file=examples/C7/flows/pushrelabel.go region=discharge
for excess[v] > 0 {
    if next[v] == len(r.Out[v]) { // no residual arc of v leads down: relabel
        old := height[v]
        height[v] = 2 * d.N
        for _, e := range r.Out[v] {
            if _, w := r.Ends(e); r.Room[e] > 0 {
                height[v] = min(height[v], height[w]+1)
            }
        }
        next[v] = 0
        r.relabeled(v, old, rule)
        continue
    }
    e := r.Out[v][next[v]]
    r.Seen++
    if _, w := r.Ends(e); r.Room[e] > 0 && height[v] == height[w]+1 {
        x := min(excess[v], r.Room[e])
        r.pushed(v, w, x, x == r.Room[e])
        push(e, x)
    } else {
        next[v]++ // this arc is of no use before the next relabel of v
    }
}
```

## Daha iyi kurallar

Teorem, etkin köşelerin her sırasına izin verir. İyi seçersek sınır iyileşir.

- *İlk giren ilk çıkar.* Etkin köşeleri bir kuyrukta tutun ve her zaman ilkini olabildiğince boşaltın. O zaman $O(n^3)$ adım olur. Bu, @exr:fcut-fifo alıştırmasıdır.
- *En yüksek köşe.* Her zaman yüksekliği en büyük olan bir etkin köşe alın. O zaman $O(n^2 \sqrt m)$ adım olur ve bu sınır iyileştirilemez. Cheriyan ve Maheshwari'nin bu sonucunu [@cheriyan1989] ifade ediyoruz, ispatlamıyoruz.

$n^2$'ye yakın $m$ için iki sınır da $O(n^3)$'tür; @alg:flw-dinitz algoritmasının $O(n^2 m)$ sınırı ise $O(n^4)$'tür.

Uygulamada üçüncü bir fikir daha önemlidir. Bir çalışmanın iki bölümü vardır. Önce su $t$'ye iner. $t$ daha fazlasını alamadığında, geri kalan su $s$'ye geri akmak için $n$ yüksekliğinin üstüne tırmanmalıdır. Yükseklikler birer birer tırmanabilir ve bu yavaştır. Ama bir anda, $0 < k < n$ olmak üzere, hiçbir köşenin yüksekliğinin $k$ olmadığını varsayın. Bu bir *gediktir*. Artık ağın bir yayı en çok 1 iner, dolayısıyla gediğin üstündeki su artık $t$'ye ulaşamaz. $k < h(v) < n$ olan bütün köşeleri bir kerede $n + 1$ yüksekliğine kaldırın. @eq:fcut-valid koşulu korunur: artık ağın, kaldırılan bir köşeden çıkan bir yayı da gediğin üstünde biter, dolayısıyla bitişinin yüksekliği artık en az $n$'dir. @sec:fcut-computing kısmında bu kural bazı ağlarda adımların onda dokuzundan fazlasını kazandırır.

::: pitfall pit:fcut-preflow-value (Bir çalışmanın ortasındaki değer)
Çalışma sırasında $t$'nin fazlalığı büyür, ama bu bir akışın değeri değildir. Ön akış önce fazlalığını $s$'ye geri vermelidir. Size yalnızca en küçük kesim gerekiyorsa daha erken durabilirsiniz. $D_f$'de hiçbir etkin köşe $t$'ye ulaşamaz olur olmaz, $t$'ye ulaşamayan köşeler bir en küçük kesim oluşturur (@exr:fcut-preflow-not-flow içinde küçük bir örnek vardır).
:::

::: check chk:fcut-push-relabel
1. @ex:fcut-push-run içinde $at$'nin kapasitesini 1'den 2'ye çıkarın. Hangi adımlar değişir ve akışın değeri nedir?
2. Algoritma neden $h(s) = n - 1$ değil de $h(s) = n$ alır?
3. İspat, yükseklikleri sınırlarken etkin köşenin fazlalığının pozitif olduğunu nerede kullanır?
:::
