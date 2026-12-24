---
title: Tahminle kontrol
source: content/S4-big-numbers/11-estimate-then-compute/04-est4-check.md
source_hash: "d0c65188"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tahmin, yazılı bir cevabın ve bir hesap makinesinin cevabının hızlı bir kontrolüdür. Size kesin cevabı söylemez ama bir cevabın doğru cevaptan uzak olup olmadığını söyler.

## Yazılı bir çarpımı kontrol edin

Eren, $46 \times 25$ çarpımını kâğıt üzerinde yapıyor. @fig:est4-check-work içindeki resme bakın.

::: figure fig:est4-check-work {fig=s4-est4-check-work width=0.85}
$46 \times 25$ çarpımının iki yazılı çözümü. (a) Eren, $46 \times 20$ için 92 yazdı ve 322 buldu. (b) 0 ile birlikte ikinci satır 920 olur ve çarpım 1150 çıkar.
:::

Eren, adımlarına bakmadan önce tahmin yapıyor. 46, 50'ye yakın ve 25, 20 ile 30 arasında. O hâlde çarpım $50 \times 20 = 1000$ ya da $50 \times 30 = 1500$ civarındadır. Çarpım kesinlikle $40 \times 20 = 800$'den büyüktür. Eren'in bulduğu 322 çok küçüktür.

Şimdi Eren hatayı arıyor. İlk satır $46 \times 5 = 230$'dur. İkinci satır $46 \times 20$'dir. Bu, Bölüm 4'teki gibi, $46 \times 2 = 92$ sayısının bir basamak sola kaydırılmış hâlidir: 920. Eren 0'ı unutmuş. 920 ile $230 + 920 = 1150$ bulur ve bu sayı tahmine yakındır.

::: example ex:est4-calculator (Hesap makinesini kontrol edin)
Canan, $608 \times 7$ için hesap makinesi kullanıyor ve makine 476 gösteriyor. Bu doğru mu?

*Cevap.* 608, 600'e yakındır ve $600 \times 7 = 4200$. 608, 600'den büyük olduğu için cevap 4200'den büyük olmalıdır. Demek ki 476 yanlıştır. Canan 608 yerine 68 yazmış: $68 \times 7 = 476$. Kesin çarpım $608 \times 7 = 4256$'dır.
:::

Hesap makinesi her adımı hatasız yapar. Ama sizin yazdığınız sayıları kullanır. Bir rakamı atlarsanız ya da bir tuşa iki kez basarsanız yanlış cevap verir. Tahmin, bu tür hataları bulur.

## Yazılı bir toplamı kontrol edin

Tahmin, yazılı bir toplamdaki sütun hatalarını da bulur. Kim, $2765 + 148$ işlemini yapıyor ve 4245 buluyor. Eren tahmin ediyor: 2765, 3000'e yakın ve 148, 100'e yakın. O hâlde toplam yaklaşık $3000 + 100 = 3100$'dür ve 4245 çok büyüktür.

Kim, sütunlarına bakıyor. 148'in 1'ini binler sütununa yazmış, yani 148 yerine 1480 toplamış. Rakamlar doğru sütunlara, birler birlerin altına gelecek biçimde yazılınca $2765 + 148 = 2913$ bulur. Bu, 3100 tahminine yakındır.

::: example ex:est4-columns (Hangi toplam doğru?)
Üç çocuk $5206 + 397$ işlemini yapıyor. 9176, 5603 ve 5593 buluyorlar. Hangi cevap doğru?

*Cevap.* 5206, 5000'e yakındır ve 397, 400'e yakındır. O hâlde toplam yaklaşık 5400'dür. 9176 çok büyüktür, yani 397 yanlış sütunlara yazılmıştır. 5603 ve 5593 ikisi de 5400'e yakındır. Tahmin bunlar arasında seçim yapamaz, bu yüzden yeniden toplayın: $5206 + 397 = 5603$.
:::

## Oyun: Hangisi doğru?

2 ya da 3 oyuncu ve bir okuyucu için bir oyun. Okuyucunun kartları var. Her kartta bir çarpım ya da bölüm ve üç cevap var. Yalnızca bir cevap doğrudur. Diğer ikisinde bir rakam fazla ya da bir rakam eksiktir.

1. Okuyucu bir kart gösterir ve okur.
2. Oyuncular akıllarından tahmin eder. Kâğıt kullanmazlar.
3. Doğru cevabı ilk gösteren oyuncu tahmini söyler.
4. Cevap ve tahmin doğruysa oyuncu kartı kazanır. Değilse diğer oyuncular deneyebilir.
5. 10 karttan sonra en çok kartı olan oyuncu kazanır. Sonra yeni bir oyuncu okuyucu olur.

@fig:est4-game oyunun bir kartını gösteriyor.

::: figure fig:est4-game {fig=s4-est4-game width=0.85}
Oyunun bir kartı: $38 \times 24$ ve cevaplar 91, 912 ve 9120.
:::

Bu kartta çarpım $38 \times 24$'tür. Kim, 912'yi gösterir ve “yaklaşık $40 \times 20 = 800$” der. 91 çok küçüktür, 9120 ise çok büyüktür. Kim kartı kazanır.

Oyun hakkında konuşun. Kartlardaki yanlış cevaplar neden on kat büyük ya da on kat küçüktür? Tahmin 912 ile 921 arasında seçim yapabilir mi? Arkadaşlarınız için üç yeni kart hazırlayın.

::: pitfall pit:est4-trust-machine (Hesap makinesi her zaman doğru değildir)
Canan şöyle diyor: “Hesap makinesi her zaman doğru sonucu verir.” Ama hesap makinesi yalnızca onun bastığı tuşlarla çalışır. Hikâyede Canan, 38 yerine 380 yazmış ve hesap makinesi $380 \times 24 = 9120$ vermiş. Önce tahmin edin, sonra hesap makinesini kullanın.
:::

::: check chk:est4-check
1. Kim, $53 \times 19 = 1007$ yazıyor. Bu yaklaşık doğru mu?
2. Bir hesap makinesi $4206 \div 6 = 71$ gösteriyor. Tahmin edin ve doğru olup olmadığını söyleyin.
3. $29 \times 31$ için bir doğru ve iki yanlış cevabı olan bir oyun kartı hazırlayın.
:::
