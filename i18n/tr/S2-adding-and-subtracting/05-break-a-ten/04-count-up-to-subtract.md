---
title: Çıkarmak için ileriye doğru sayın
source: content/S2-adding-and-subtracting/05-break-a-ten/04-count-up-to-subtract.md
source_hash: "a7eb13b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren 62 sayfalık bir kitap okuyor. 38 sayfasını okudu. Kaç sayfa kaldı? $62 - 38$ işlemini onluk bozarak bulabilirsiniz: 62, 5 onluk ve 12 birliktir, bu yüzden $12 - 8 = 4$ ve $5 - 3 = 2$ olur. Cevap 24'tür. İşte onluk bozmadan, ikinci bir yol.

Soruya başka bir gözle bakın: 38'den 62'ye kadar ne kadar var? Üzerinde sayı olmayan bir doğru çizin ve 38'i sol uca yakın bir yere koyun. Sonra @fig:break-count-up içindeki gibi kolay adımlarla 62'ye doğru sıçrayın.

::: figure fig:break-count-up {fig=s2-break-count-up width=0.85}
Boş sayı doğrusunda ileriye doğru sayarak $62 - 38$: 38'den 40'a 2, 40'tan 60'a 20 ve 60'tan 62'ye 2.
:::

Önce 38'den bir sonraki onluğa, 40'a sıçrayın. Bu 2'lik bir sıçramadır. Sonra onar onar 40'tan 60'a sıçrayın. Bu 20'lik bir sıçramadır. Son olarak 60'tan 62'ye sıçrayın. Bu da 2'lik bir sıçramadır. Sıçramaları toplayın: $2 + 20 + 2 = 24$. Demek ki $62 - 38 = 24$ ve Eren'in 24 sayfası kaldı. İki yol da 24 verir.

::: proposition prop:brk-count-up (Çıkarmak için ileriye doğru sayın)
Büyük bir sayıdan küçük bir sayıyı çıkarmak için küçük sayıdan büyük sayıya sıçramalarla ileriye doğru sayın. Sıçramaların büyüklüklerini toplayın. Toplam, farktır.
:::

::: proof (Neden işe yarar)
$62 - 38$ işlemine bakın. Sıçramalar sizi 38'den 62'ye götürür, bu yüzden $38 + 24 = 62$ olur. Bir işlem ailesinde bir toplama, bir çıkarma da verir: $38 + 24 = 62$ ise $62 - 24 = 38$ ve $62 - 38 = 24$ olur. Fark, iki sayının birbirinden ne kadar uzak olduğunu söyler (@sec:how-many-more).
:::

İki sayı birbirine yakınsa ileriye doğru saymak iyi bir yoldur. $503 - 497$ işlemine bakın. Onluk bozarak yaparsanız ortada bir sıfır çıkar ve bu Bölüm 6'da gelir. İleriye doğru saymak ise hızlıdır: 497'den 500'e 3, 500'den 503'e 3 daha vardır, @fig:break-count-up-close içindeki gibi. Demek ki $503 - 497 = 6$.

::: figure fig:break-count-up-close {fig=s2-break-count-up-close width=0.55}
İleriye doğru sayarak $503 - 497$: 500'e 3, sonra 503'e 3 daha.
:::

::: example ex:brk-sticker-book (Bir çıkartma defteri)
Canan'ın çıkartma defterinde 75 çıkartmalık yer var. İçine 48 çıkartma yapıştırmış. Daha kaç çıkartma yapıştırabilir? 48'den ileriye doğru sayın: 50'ye varmak için 2, 70'e varmak için 20, 75'e varmak için 5. Bu, $2 + 20 + 5 = 27$ eder. Canan 27 çıkartma daha yapıştırabilir.
:::

Hangi yol en iyisi? Bu sayılara bağlıdır. $91 - 6$ gibi küçük bir sayıyı çıkarırken onluk bozun. İki sayı $81 - 79$ gibi birbirine yakınsa ileriye doğru sayın. İki yolu da deneyin ve cevabınızı kontrol etmek için öbür yolu kullanın.

## Oyun: Bozun ve çıkarın

Onluk taban blokları (ya da onar çubuklu desteler ve tek çubuklar) ve bir zar gerekir. İki ya da üç kişiyle oynayın. Her oyuncu 5 çubukla başlar: bu 50 eder. Oyuncular sırayla oynar.

Sıra size gelince zarı atın ve bloklarınızdan o kadar küçük küp alın. Yeterli küçük küpünüz yoksa önce bir çubuğu on küçük küpe bozun. Sonra yeni sayınızı yüksek sesle söyleyin. Öteki oyuncular kontrol eder. Zar, elinizde kalandan büyük gelirse o turu atlarsınız. Elinde hiçbir şey kalmayan ilk oyuncu kazanır. @fig:break-game bir turu gösteriyor.

::: figure fig:break-game {fig=s2-break-game width=0.85}
Oyunun bir turu. (a) Kim'in 4 çubuğu ve 3 küçük küpü var, yani sayısı 43. Zar 5 geldi. (b) Bir çubuğu on küçük küpe (beyaz) bozuyor ve 5 küçük küp alıyor.
:::

@fig:break-game (a) içinde Kim'in 43'ü var ve zar 5 geldi. Yalnızca 3 küçük küpü var. Bu yüzden bir çubuğu bozuyor ve şimdi 3 çubuğu ile 13 küçük küpü oluyor. @fig:break-game (b) içindeki gibi 5 küçük küp alıyor. “38” diyor. Ötekiler kontrol ediyor: $43 - 5 = 38$.

::: check chk:brk-count-up
1. $71 - 46$ işlemini ileriye doğru sayarak bulun. Sıçramaları çizin.
2. $302 - 296$ işlemini ileriye doğru sayarak bulun.
3. $81 - 79$ işlemini yapın. Sizin için hangi yol daha hızlı: onluk bozmak mı, ileriye doğru saymak mı?
:::
