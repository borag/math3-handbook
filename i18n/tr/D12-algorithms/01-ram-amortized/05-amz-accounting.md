---
title: Muhasebe yöntemi
source: content/D12-algorithms/01-ram-amortized/05-amz-accounting.md
source_hash: "ad7f753e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dükkân, sunması 1 madenî paraya mal olan bir hizmeti 3 madenî paraya satıyor ve kalan 2 madenî parayı biriktiriyor. Ara sıra büyük bir fatura geliyor ve birikim onu ödüyor. Birikim hiç tükenmezse dükkân, bütün satışlarda satış başına 3 madenî paradan fazla ödemez. @sec:amz-aggregate içindeki dinamik dizi de aynı biçimde çalışır: eklemelerin çoğu 1'e mal olur, seyrek yapılan kopyalamalar ise birikimden ödenir.

## Krediler

Her işleme, gerçek maliyeti $c_i$'den farklı olabilen bir $\hat{c}_i$ amortize maliyeti yükleyen yönteme **muhasebe yöntemi** (accounting method) denir. $\hat{c}_i > c_i$ olduğunda fark, veri yapısında, çoğu zaman bazı öğelerin üzerinde kredi olarak saklanır. $\hat{c}_i < c_i$ olduğunda saklanan krediler farkı öder. Kural şudur: saklanan krediler hiçbir zaman negatif olmaz. $m$ işlemden sonra saklanan krediler $\sum_{i \le m} (\hat{c}_i - c_i) \geq 0$ olur, dolayısıyla $\hat{c}_i$ değerleri @def:amz-amortized-cost anlamında amortize maliyetlerdir.

Yöntem, yüklerin iyi seçilmesini ve saklanan kredilerin yettiğini gösteren, bu kredilere ilişkin bir değişmezi gerektirir. Toplu analizin yapamadığı bir şeyi yapar: farklı türden işlemlere farklı yükler verebilir.

## Üç kredili dinamik dizi

Her ekleme için 3 kredi yükleyin. Bir kredi yeni öğenin yazılmasını öder, öbür ikisi biriktirilir. Değişmez şudur: $n$ öğe ve $c$ kapasite için biriken krediler en az $2n - c$'dir.

Başlangıçta, $n = c = 0$ iken değişmez geçerlidir. Dolu olmayan bir bloğa ekleme yapmak birikime 2, $2n - c$ değerine de 2 ekler. Dolu bir bloğa ekleme yapılırken $n = c$ olur, dolayısıyla birikim en az $2c - c = c$'dir ve $c$ kopyalamayı öder. Eklemeden sonra $n = c + 1$ ve kapasite $2c$ olur. Bu yüzden değişmez $2(c+1) - 2c = 2$ kredi ister ve ekleme tam 2 kredi biriktirir. $c = 0$ için 1 kredi ister. Yani krediler hiç tükenmez ve $n$ ekleme en çok $3n$ adıma mal olur. Bu, 2'nin kuvvetlerinin toplamı kullanılmadan yine @thm:amz-dynamic-array sonucudur.

## İki yığıttan yapılmış bir kuyruk

Kuyruk, öğelerini geliş sırasıyla, yani ilk giren ilk çıkar düzeniyle geri verir. Birçok sistem yalnızca yığıt sunar ve yığıt son öğeyi ilk olarak geri verir. İki yığıt bir kuyruk oluşturur. Yeni öğeler giriş yığıtına gider. Öndeki öğeyi almak için çıkış yığıtı kullanılır. Çıkış yığıtı boşsa giriş yığıtı öğe öğe ona aktarılır. Bu aktarma sırayı tersine çevirir, böylece en eski öğe @fig:amz-two-stacks ile gösterildiği gibi çıkış yığıtının tepesine gelir.

::: algorithm alg:amz-two-stack-queue (İki yığıttan kuyruk)
Girdi: başlangıçta ikisi de boş olan $\mathit{In}$ ve $\mathit{Out}$ yığıtları.

1. Kuyruğa ekle($x$): $x$'i $\mathit{In}$ üzerine itin
2. Kuyruktan çıkar:
3. $\quad$ eğer $\mathit{Out}$ boşsa: $\mathit{In}$ boş olmadığı sürece $\mathit{In}$'den bir öğe çekin ve onu $\mathit{Out}$ üzerine itin
4. $\quad$ eğer $\mathit{Out}$ boşsa: “boş” döndürün
5. $\quad$ $\mathit{Out}$'tan bir öğe çekin ve onu döndürün
:::

::: figure fig:amz-two-stacks {fig=d12-amz-two-stacks width=0.9}
1, 2, 3 ve 4'ün kuyruğa eklenmesinden sonra bir çıkarma. Çıkış yığıtı boştur, bu yüzden dört öğe giriş yığıtından çıkış yığıtına geçer ve sıraları tersine döner. Sonra çekme en eski öğe olan 1'i döndürür. Bu çıkarma 9 itme ve çekmeye mal olur, sonraki üç çıkarmanın her biri 1'e mal olur.
:::

Go'da çıkarma, her itmeyi ve her çekmeyi bir adım sayar:

```go file=examples/D12/amortized/queue.go region=dequeue
if len(q.out) == 0 { // move the in-stack onto the out-stack
    for len(q.in) > 0 {
        x := q.in[len(q.in)-1]
        q.in = q.in[:len(q.in)-1]
        q.out = append(q.out, x)
        q.Steps += 2 // one pop and one push
    }
}
if len(q.out) == 0 {
    return 0, false
}
x := q.out[len(q.out)-1]
q.out = q.out[:len(q.out)-1]
q.Steps++
```

::: proposition prop:amz-two-stack-queue (İki yığıttan kuyruk)
@alg:amz-two-stack-queue öğeleri kuyruğa eklenme sıralarıyla geri verir. Boş yığıtlardan başlayarak $e$ ekleme ve $d$ çıkarmadan oluşan bir dizi en çok $3e + d$ itme ve çekmeye mal olur, dolayısıyla $m$ işlem en çok $3m$'ye mal olur.
:::

::: proof
Doğruluk. Değişmez şudur: kuyruğun öğeleri, en eskiden en yeniye doğru, önce $\mathit{Out}$ öğeleridir (tepeden aşağıya), ardından $\mathit{In}$ öğeleridir (aşağıdan yukarıya). Değişmez boş yığıtlar için geçerlidir. Bir ekleme en yeni öğeyi $\mathit{In}$'in tepesine, yani sıranın sonuna koyar. 3. satırdaki aktarma yalnızca $\mathit{Out}$ boşken olur ve $\mathit{In}$'in en alttaki öğesini $\mathit{Out}$'un tepesine koyar, böylece sırayı korur. Sonra 5. satır en eski öğeyi çeker.

Maliyet. Her ekleme için 3, her çıkarma için 1 yükleyin. Bir ekleme kendi itmesi için 1 öder ve yeni öğenin üzerinde 2 kredi bırakır. Aktarılan bir öğe, $\mathit{In}$'den bir çekme ve $\mathit{Out}$ üzerine bir itme gerektirir ve bunlar öğenin 2 kredisiyle ödenir. 5. satırdaki çekmeyi çıkarmanın yükü öder. Böylece “$\mathit{In}$ üzerindeki her öğe 2 kredi taşır” değişmezi baştan sona geçerlidir ve krediler hiçbir zaman negatif olmaz.
:::

::: lean prop:amz-two-stack-queue
:::

Paketin testi, Go kuyruğu ve kuyruk olarak kullanılan bir Go dilimi üzerinde $10^5$ rastgele işlem yapar. İkisinin de aynı öğeleri verdiğini ve maliyetin $3m$'nin altında kaldığını kontrol eder.

::: check chk:amz-accounting
1. Dinamik dizide, dolu olmayan bir bloğa eklemeler neden 1 değil 2 kredi biriktirir?
2. 1, 2, 3'ü kuyruğa ekleyin, iki kez çıkarın, 4 ve 5'i ekleyin ve üç kez çıkarın. Her işlemden sonra yığıtları ve toplam maliyeti yazın.
3. @alg:amz-two-stack-queue içinde, 3. satır giriş yığıtını $\mathit{Out}$ boş olmadığında da aktarırsa ne bozulur?
:::
