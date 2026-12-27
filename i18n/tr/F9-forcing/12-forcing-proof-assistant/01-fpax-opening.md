---
title: Bir makine neyi kontrol etti?
source: content/F9-forcing/12-forcing-proof-assistant/01-fpax-opening.md
source_hash: "5d20f591"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Han ve van Doorn'un projesinde [@han2020] bir bilgisayar uzun bir dosyanın son satırını kabul etti. Bu satır düz sözlerle şunu söyler: ZFC aksiyomlarından CH'nin bir ispatı yoktur, CH'nin değillemesinin de bir ispatı yoktur. Bir bilgisayar bütün ispatlar hakkındaki bir cümleyi nasıl kontrol edebilir? İspatlar sonsuz sayıdadır.

Bilgisayar bütün ispatlara bakmaz. Cümlenin *bir* ispatını kontrol eder ve bu ispat, programın dilinde yazılmış sonlu bir metindir.

## Terimler ve tipler

Lean gibi bir ispat asistanı yalnızca iki şey bilir: *tipler* ve *terimler*. $2$ sayısı, $\mathbb{N}$ tipinin bir terimidir. Bir önerme de bir tiptir ve önermenin bir ispatı bu tipin bir terimidir. Program bir ispatı kontrol etmek için bir terimin tipini hesaplar ve onu önermeyle karşılaştırır. Programın bunu yapan küçük parçası *çekirdek*tir. Geri kalan her şey, örneğin bir ispat araması, yalnızca çekirdek için terimler üretir.

Demek ki program bir kümenin, bir modelin ya da bir zorlama kısmi sıralı kümesinin ne olduğunu bilmez. Cohen'in teoremi için birinin bunu ona anlatması gerekir.

## Yazılması gereken üç şey

“CH, ZFC'den bağımsızdır” sonlu metinler hakkında bir cümledir. İlk lemmadan önce üç şey hazır olmalıdır.

1. *Aksiyomlar.* ZFC bir cümleler kümesidir ve sonsuzdur: her formül için bir ayırma aksiyomu vardır. Bu yüzden formüller programın nesneleri olmalıdır. Bir formüller tipine, bu tipin içinde de ZFC adlı bir kümeye ve CH adlı bir cümleye ihtiyacımız vardır.
2. *İspat kavramı.* Bir kalkülüsün kesin kurallarıyla verilen bir “$\varphi$, $T$'den türetilebilir” bağıntısına ihtiyacımız vardır.
3. *Modellerin yaşadığı yer.* Bir türetimin olmadığını göstermek için, içinde aksiyomların sağlandığı ve CH'nin sağlanmadığı bir şeye ihtiyacımız vardır. Programda $\mathbf{V}$ sınıfı yoktur. İşi programın kendi tipleri yapmalıdır.

İlk iki şey Kısım 12.3'ün, üçüncüsü ise Kısım 12.2 ve 12.4'ün konusudur.

Sonuca güvenmek istiyorsanız ilk iki şeyi okumanız gerekir. Dosyada yanlış bir yerine koyma aksiyomu varsa, denetleyici başka bir teori hakkında bir teorem ispatlar. Ama ispatı okumanız gerekmez. Lean 3'teki projede ilk iki şey, 21 000'den fazla satırın küçük bir parçasıdır.

## Teoremi hangi teori ispatlar?

Dosyanın son satırına yeniden bakın. Satırda “ZFC tutarlıysa” diye bir varsayım yoktur. Tutarsız bir teori her şeyi ispatlar, bu yüzden bu satır ZFC'nin tutarlı olmasını gerektirir. Gödel'in ikinci teoremi (@thm:inc-second) gereğince, ZFC tutarlıysa bunu ispatlamaz. Demek ki program ZFC'de olmayan ilkeler kullanır.

Lean için bu güç bilinmektedir. Carneiro [@carneiro2019], Lean'in tip teorisinin kümeler teorisi içinde bir modelini verdi. İhtiyaç duyduğu teori, sonsuz sayıda aksiyom daha eklenmiş ZFC'dir: her $n$ doğal sayısı için “en az $n$ tane erişilemez kardinal vardır” aksiyomu (@def:cum-inaccessible). Öbür yönde, Lean kendi seçim aksiyomuyla bu teorinin her sonlu parçasının modellerini kurabilir. Demek ki “Lean bunu ispatladı” sözü, bu kardinallere göreli bir iddiadır.

@thm:cnch-independence daha azını söyler: ZF tutarlı *ise* ZFC ne CH'yi ne de $\neg$CH'yi ispatlar. Sonlu nesnelerin zayıf bir teorisi bunu ispatlayabilir, çünkü ispat bir türetimi başka bir türetime dönüştürür. Demek ki Lean'deki satır ile Kısım 6.4'teki teorem iki farklı teoremdir ve bir makine bize hangisini kastettiğimizi söyletir.

::: pitfall
“Bir bilgisayar tarafından kontrol edildi” sözü “varsayımsız doğrudur” demek değildir. Çekirdek, son satırın tip teorisinin kurallarından çıktığını kontrol eder. Bu kuralların tutarlı olduğu varsayımı yerinde kalır, son satırın kastettiğimiz şeyi söyleyip söylemediği sorusu da öyle.
:::

::: check chk:fpax-opening
1. Bir dosya bir formüller tipi, bir `ZFC` kümesi ve bir `CH_f` cümlesi tanımlıyor ve `CH_f` cümlesinin `ZFC` kümesinden bir türetiminin olmadığını ispatlıyor. Yanlışlıkla `ZFC` boş küme olmuş. Çekirdek itiraz eder mi? Dosya neyi ispatlamıştır?
2. ZFC aksiyomlarını dosyada art arda sıralamak neden yeterli değildir?
3. Lean'in “ZFC tutarlıdır” cümlesini ispatladığını varsayın. Bu, Gödel'in ikinci teoremiyle çelişir mi?
:::
