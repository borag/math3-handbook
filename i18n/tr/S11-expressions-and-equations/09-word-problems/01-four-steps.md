---
title: Sözel bir problem için dört adım
source: content/S11-expressions-and-equations/09-word-problems/01-four-steps.md
source_hash: "dae571ce"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir spor kulübü forma sipariş ediyor. Her forma 6 lira, teslimat da bütün sipariş için 15 lira tutuyor. Fatura 117 lira. Kulüp kaç forma sipariş etti? @fig:wor-four-steps, bu hikâyeyi bir cevaba dönüştüren dört adımı gösteriyor.

::: figure fig:wor-four-steps {fig=s11-wor-four-steps width=0.95}
Formalar için dört adım: (a) bilinmeyeni adlandırma, (b) denklemi yazma, (c) onu çözme, (d) cevabı kontrol etme ve sözle söyleme. Kesikli çizgili döngü, kontrolün denkleme değil, hikâyeye döndüğünü gösterir.
:::

## Dört adım

Formalar için dört adım şöyledir. Her adımı kapatın, kendiniz yapın ve sonra karşılaştırın.

::: example ex:wor-shirts (Kulüp için formalar)
Adım 1. Bilinmeyeni birimiyle birlikte adlandırın. Forma sayısına $n$ deyin. O hâlde $n$ bir doğal sayıdır, çünkü formaları sayar.

Adım 2. Denklemi yazın. Formalar $6n$ lira tutar ve teslimat 15 lira ekler. Fatura 117 liradır. Böylece denklem $6n + 15 = 117$ olur.

Adım 3. Denklemi Bölüm 6'daki gibi çözün.

$$
\begin{aligned} 6n + 15 &= 117 && \text{denklem} \\ 6n &= 102 && \text{iki taraftan da } 15 \text{ çıkarın} \\ n &= 17 && \text{iki tarafı da } 6\text{'ya bölün} \end{aligned}
$$

Adım 4. Sözle cevaplayın ve hikâyeye göre kontrol edin. Kulüp 17 forma sipariş etti. Kontrol: 17 forma $17 \cdot 6 = 102$ lira tutar, teslimatla birlikte fatura $102 + 15 = 117$ lira olur. Bu, hikâyedeki faturadır.
:::

2\. adımda faturayı iki yolla yazdık. Yollardan biri hesaplanan faturadır: $6n + 15$. Öbürü hikâyenin verdiği faturadır: 117. Denklem, iki yolun da aynı lira sayısını verdiğini söyler. Bir hikâye için bunu yapan denklemin bir adı vardır.

::: definition def:wor-model (Model) {lean="none: a word of school language for an equation that stands for a story, not a statement"}
Bir hikâyenin **model**i, hikâyenin yerine geçen bir denklemdir. İçindeki her harf, birimiyle birlikte hikâyeden bir sayıdır ve iki taraf aynı miktarı iki yolla söyler. Buna **matematiksel model** de deriz.
:::

Demek ki $6n + 15 = 117$, forma hikâyesinin bir modelidir. Model, formaların renklerini ve kulübün adını unutur. Sorunun ihtiyaç duyduğu sayıları tutar. Modeli çözdüğümüzde $n$ sayısını buluruz, sonra bu sayının ne anlama geldiğini söylemek için hikâyeye döneriz.

::: example ex:wor-cinema (Bir grup için biletler)
Bir sinema bileti yetişkin için 9 lira, çocuk için 6 liradır. 2 yetişkin ve birkaç çocuktan oluşan bir grup 54 lira ödüyor. Grupta kaç çocuk var?

Adım 1. Çocuk sayısına $c$ deyin.

Adım 2. Yetişkinler $2 \cdot 9 = 18$ lira, çocuklar $6c$ lira öder, bu yüzden $18 + 6c = 54$ olur.

Adım 3. 18 çıkarın: $6c = 36$. 6'ya bölün: $c = 6$.

Adım 4. Grupta 6 çocuk vardır. Kontrol: $18 + 6 \cdot 6 = 18 + 36 = 54$ lira.
:::

$6 + 15n = 117$ denklemi, forma hikâyesinin bir modeli değildir. Bu bir denklemdir ve çözümü $n = 7.4$'tür. Ama her formanın 15 lira, teslimatın 6 lira tuttuğunu söyler. Bu başka bir hikâyedir. Çözmeden önce denkleminizi bir hikâye olarak geri okuyun ve problemle karşılaştırın.

## İki yaygın hata

::: pitfall pit:wor-name (Bilinmeyeni bir sayı olarak adlandırın)
“$x$ = Ayşe” ya da “$t$ = zaman” yazmayın. Ayşe bir kişidir, harf ise bir sayının yerine geçer. “$x$, Ayşe'nin lira cinsinden payıdır” ya da “$t$, saat cinsinden zamandır” yazın. Birim, cevabı nasıl okuyacağınızı söyler. $t$ saat cinsinden bir zaman ise $t = 0.5$, yarım saattir. Birimi adlandırmadıysanız bunun yarım saat mi yoksa yarım dakika mı olduğunu söyleyemezsiniz.
:::

Bazen denklemin çözümü vardır ama hikâye bu çözümü kabul etmez. 230 kişilik bir gezide her biri 50 koltuklu otobüsler kullanılıyor. Kaç otobüs gerekir? Otobüs sayısına $b$ deyin. Her koltuk doluysa $50b = 230$ ve $b = 4.6$ olur. Ama 4.6 otobüs diye bir şey yoktur. @fig:wor-buses cevabı gösteriyor.

::: figure fig:wor-buses {fig=s11-wor-buses width=0.8}
50 koltuklu otobüslerle 230 kişi. Dört dolu otobüs 200 kişi taşır ve son 30 kişi için beşinci bir otobüs gerekir. Bu otobüste 20 boş koltuk vardır.
:::

::: pitfall pit:wor-story (Denklemin hikâyeye uymayan bir çözümü)
Modelin bir çözümü her zaman sorunun cevabı değildir. Bilinmeyen otobüs, insan ya da forma sayıyorsa bir doğal sayı olmalıdır. Bir uzunluk ya da yaş ise negatif olamaz. Gezi için $b = 4.6$, 4 otobüsün yetersiz olduğunu söyler, bu yüzden cevap 5 otobüstür. 3 üyeli bir kulüpte kız sayısı erkek sayısından 5 fazladır. $k$ kız olduğunda model $k + (k - 5) = 3$ olur, böylece $k = 4$ ve $-1$ erkek bulunur. Bu hikâyeye uyan bir kulüp yoktur, bu yüzden hikâyenin cevabı yoktur.
:::

::: check chk:wor-four-steps
1. Bir çanta 7 lira, bir kalem 2 liradır. Bir çanta ve birkaç kalemi 19 liraya alıyorsunuz. Bilinmeyeni adlandırın, denklemi yazın, çözün ve sözle cevaplayın.
2. “Bir sayı tutuyorum, 4 çıkarıyorum, 3 ile çarpıyorum ve 15 buluyorum” hikâyesinin modeli hangi denklemdir? (a) $3n - 4 = 15$; (b) $3(n - 4) = 15$. Sayıyı bulun.
3. 100 öğrenci, her biri 8 öğrenci taşıyan teknelerle geziye gidiyor. Kaç tekneye ihtiyaçları var?
:::
