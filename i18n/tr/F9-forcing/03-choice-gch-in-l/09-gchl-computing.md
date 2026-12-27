---
title: Hesaplama
source: content/F9-forcing/03-choice-gch-in-l/09-gchl-computing.md
source_hash: "44fa221d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$<_{\mathbf{L}}$ sıralaması başlangıcında nasıl görünür? $\mathbf{L}$'nin ilk aşamaları sonludur, bu yüzden bir program bu sıralamayı yazabilir. Program, @sec:gchl-diamond kısmındaki tahmin etmenin sonlu sayıda adımda neden olanaksız olduğunu da gösterebilir.

## İlk 65 536 küme

Sonlu $n$ için $L_n = V_n$ olur (@prop:cstr-levels). Buna göre $L_4$'ün 16 elemanı, $L_5$'in $2^{16} = 65\,536$ elemanı vardır. Bir kümeyi, Kısım 1.9'daki gibi, Ackermann kodu $\#x$ ile gösteririz. $0, \dots, 15$ kodları $L_4$'ün elemanlarıdır.

@def:gchl-order tanımını doğrudan kullanmak için formüllerin bütün kodları gerekirdi ve bunların büyük bölümü çok büyük sayılardır. Yöntem, bütün yeni kümeleri tanımlayacak kadar uzun olan her formül listesi için çalışır. Bu yüzden kısa bir liste seçip onu sabit tutarız. $E_k$ şu formül olsun:
$$ x_0 = x_1 \ \vee \ x_0 = x_2 \ \vee \ \dots \ \vee \ x_0 = x_k , $$ {#eq:gchl-list}
$E_0$ da yanlış bir formül olsun. *Kısa liste* $E_0, E_1, E_2, \dots$ listesidir. Bu liste sonlu bir aşama üzerinde her alt kümeyi tanımlar: $k$ elemanlı bir küme, parametreler kendi elemanları olmak üzere $E_k$ ile tanımlanır. Dolayısıyla $m$ elemanlı bir aşama için sonlu $E_0, \dots, E_m$ listesi yeterlidir.

::: algorithm alg:gchl-order (Sıralamasıyla birlikte sonraki aşama)
Girdi: $L_n$'nin sıralarına göre verilmiş elemanları ve $L_n$'nin her alt kümesini tanımlayan sonlu bir formül listesi. Çıktı: $L_{n+1}$'in sıralarına göre verilmiş elemanları.

1. Çıktıyı, $L_n$'nin sıralarına göre dizilmiş elemanlarıyla başlatın.
2. Listedeki her $\varphi$ formülü için, listenin sırasıyla:
   1. $L_n$'den alınan parametrelerin her $a$ dizisi için, dizilerin sırasıyla, $x = D(L_n, \varphi, a)$ olsun. $x$ henüz çıktıda değilse onu çıktının sonuna koyun.
3. Durun.
:::

Algoritma doğrudur: $x$ kümesi çıktıya, onu tanımlayan ilk $(\varphi, a)$ ikilisinde girer. Programda `Define`, $D(L_n, \varphi, a)$ kümesini bir kod olarak hesaplar.

```go file=examples/F9/diamond/diamond.go region=next
next := append([]uint64{}, stage...)
seen := map[uint64]bool{}
for _, x := range stage {
    seen[x] = true
}
for _, f := range list {
    sequences(stage, f.Params, f.Sorted, func(a []uint64) {
        if x := Define(stage, f, a); !seen[x] {
            seen[x] = true
            next = append(next, x) // f and a are the first name of x
        }
    })
}
return next
```

$E_k$ formülü için program yalnızca kesin artan dizileri dolaşır. $k$ elemanlı bir kümenin ilk adı, elemanlarının artan sıradaki listesidir. Tekrar içeren bir dizi daha küçük bir küme verir ve bu kümenin daha önce gelen bir formülü vardır. Bu yüzden $L_4$'ten $L_5$'e geçiş adımı için toplam $2^{16}$ dizi vardır, tek bir formül için $16^{16}$ dizi değil.

::: example ex:gchl-first-sets (İlk 16 küme)
Kısa listeyle $L_4$'ün sıralaması, kodlarla yazıldığında, şudur:
$$ 0, 1, 2, 3 \ | \ 4, 8 \ | \ 5, 9, 6, 10, 12 \ | \ 7, 11, 13, 14 \ | \ 15 . $$
İlk dördü $L_3$'ün elemanlarıdır. Onlardan sonra bir elemanlı yeni kümeler, ardından iki, üç ve dört elemanlı yeni kümeler gelir. Kodu 9 olan küme, kodu 6 olan kümeden önce gelir. Gerçekten de $9 = 1 + 8$, elemanları $0$ ve $2$ olan kümenin kodudur; $6 = 2 + 4$ ise elemanları $1$ ve $\{1\}$ olan kümenin kodudur. Kararı ilk parametre verir ve $0 <_{\mathbf{L}} 1$ olur.

*Başka bir liste.* Kısa listenin önüne $x_0 \notin x_1$ formülünü koyun ve sonuca *uzun liste* deyin. Şimdi her eski kümenin tümleyeni ilk formülle tanımlanır. $L_4$'ün sıralaması şuna dönüşür:
$$ 0, 1 \ | \ 3, 2 \ | \ 15, 14, 12, 13 \ | \ 8, 4, 9, 5, 10, 6, 11, 7 . $$
Daha $L_3$'te $\{1\}$ (kod 2) ve $2 = \{0, 1\}$ (kod 3) kümeleri yer değiştirmiştir.
:::

Şu tablo, 0'dan başlayarak sayarsak, beş kümenin ilk 65 536 küme arasındaki yerlerini verir:

| Küme | Kod | Yer, kısa liste | Yer, uzun liste |
| --- | --- | --- | --- |
| $2$ | 3 | 3 | 2 |
| $3$ | 11 | 12 | 14 |
| $V_3$ | 15 | 15 | 4 |
| $4$ | 2059 | 718 | 724 |
| $V_4$ | 65 535 | 65 535 | 16 |

Demek ki *sıralama formül listesine bağlıdır*, hatta formüllerin listedeki sırasına da bağlıdır. Aşamalar ise bağlı değildir. Her iki sıralamada da ilk 16 yer $L_4$'e aittir. $<_{\mathbf{L}}$ hakkındaki bir teorem, yalnızca mutlak bir formülün tanımladığı her liste için doğru olanı kullanır: bu bir iyi sıralamadır, aşamalar başlangıç dilimleridir ve sıralama mutlaktır.

$\omega$ aşamasında kısa liste yeterli değildir. Bu liste yalnızca sonlu kümeleri tanımlar, oysa $L_{\omega + 1}$ çift sayılar kümesini de içerir. Oradan itibaren bütün formüllere ihtiyacımız vardır.

## Sonu olan bir tahmin oyunu

@sec:gchl-diamond kısmındaki oyunu sonlu sayılarla oynayalım. Bir $A \subseteq \{0, \dots, n - 1\}$ kümesi alttan başlanarak gösterilir. Her $k = 1, \dots, n$ yerinde, $A \cap k$ kümesi için bir $A_k \subseteq \{0, \dots, k - 1\}$ tahminimiz vardır; burada $k = \{0, \dots, k - 1\}$ olur. Tahminler önceden belirlenir. Her $A$ en az bir kez yakalanabilir mi?

::: proposition prop:gchl-finite-game (Sonlu oyunda bir küme kaçar)
$n \ge 1$ olsun ve $k = 1, \dots, n$ için $A_k \subseteq k$ olsun. O hâlde
$$ A = \{k - 1 : 1 \le k \le n, \ k - 1 \notin A_k\} $$ {#eq:gchl-diagonal}
kümesi, $A \cap k \ne A_k$ koşulunu her $k = 1, \dots, n$ için sağlar.
:::

::: proof
$k - 1$ sayısı ancak ve ancak $A_k$'de değilse $A$'dadır. $k - 1 < k$ olduğundan, $A \cap k$ ve $A_k$ kümeleri $k - 1$'de farklıdır.
:::

Bu, Cantor'un köşegen yöntemidir. Programda bir döngüden oluşur:

```go file=examples/F9/diamond/diamond.go region=evader
var a uint64
for k := 1; k < len(guess); k++ {
    if !hfset.In(uint64(k-1), guess[k]) {
        a |= 1 << (k - 1) // k-1 is not in the guess at k, so it goes into A
    }
}
return a
```

Kaç küme kaçar? Bu, tahminlere bağlıdır. Her $k$'de $k$'den küçük çift sayıları tahmin edersek, hiçbir yerde yakalanmayan kümeler $0$'ı içermeyen kümelerdir, başkası değildir ve bunların sayısı $2^{n-1}$'dir. Bu sayı $n = 16$ için 32 768'dir. $A_k = \{k - 1\}$ tahminini yaparsak $A$, $k$'de ancak ve ancak $k - 1$ sayısı $A$'nın en küçük elemanı ise yakalanır. Bu yüzden yalnızca boş küme kaçar. Önerme gereğince hiçbir liste bundan daha iyisini yapamaz.

Aynı akıl yürütme $\Diamond$'ı neden çürütmez? $A$ kümesi $k$'deki tahminden “$k - 1$, $A$'nın elemanı mı?” sorusuyla kaçar ve bu soru yalnızca $k$'ye aittir. $\omega_1$ üzerinde her $\alpha + 1$ ardıl ordinali için böyle bir soru vardır: “$\alpha$, $A$'nın elemanı mı?” Bu yüzden her tahmin dizisi için, hiçbir ardıl ordinalde yakalanmayan bir küme vardır. Bir $\alpha$ limit ordinalinde geriye soru kalmaz. $\alpha$'nın altındaki sorular yanıtlandığında $A \cap \alpha$ kümesi bilinir. @thm:gchl-diamond ispatının yalnızca limit ordinallere bakmasının nedeni budur.

Sonlu oyun bu fikri gösterir, daha fazlasını değil. $\Diamond$ hakkında hiçbir şey ispatlamaz. Gerçekten de sonlu oyun ZFC'nin bütün modellerinde aynıdır; $\Diamond$ ise, ZFC tutarlıysa, bu modellerin bazılarında doğru, bazılarında yanlıştır.

::: check chk:gchl-computing
1. Kısa listenin sıralamasında, $L_4$'ün 16 elemanından hemen sonra hangi küme gelir?
2. $E_2$, $L_3$ üzerinde $(1, 1)$ parametreleriyle hangi kümeyi tanımlar? Program bu diziye neden ihtiyaç duymaz?
3. @eq:gchl-diagonal ile verilen $A$ kümesini $n = 4$ ve $A_k = \{k - 1\}$ tahminleri için bulun.
4. Her $k$ yerinde iki tahmin yazabildiğimizi varsayın. Hangi $n$ için her kümeyi yakalayabiliriz?
:::
