---
title: Kutular, katman katman
source: content/S7-shapes-area-and-volume/10-volume-of-boxes/03-cubv-layers.md
source_hash: "b251f75b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Küpleri tek tek saymak yavaştır. Bir kutu için çok daha hızlı sayabilirsiniz. Bu kısımda, üç uzunluktan bir kutunun hacmini veren kuralı bulacaksınız.

## Dikdörtgenler prizması

Bir tuğlanın, bir ayakkabı kutusunun ve bir odanın biçimi aynı türdendir. **Dikdörtgenler prizması**, altı yüzü olan bir geometrik cisimdir ve her yüzü bir [[rectangle|dikdörtgendir]]. Yüzler dik köşelerde birleşir. Küp, bütün yüzleri kare olan bir dikdörtgenler prizmasıdır. Bu kitapta dikdörtgenler prizmasına kutu da diyoruz.

Bir dikdörtgenler prizmasının büyüklüğünü üç uzunluk belirler: uzunluk, genişlik (önden arkaya) ve yükseklik. Genişliğe derinlik de denir.

## Katman katman saymak

@fig:cubv-layers içindeki resme bakın. Bir kutu 4 cm uzunluğunda, 3 cm genişliğinde ve 2 cm yüksekliğinde. Kutuyu 1 cm'lik küplerle doldurun. Alttaki katmanda 4 küplük 3 sıra vardır, yani $4 \times 3 = 12$ küp vardır. Bu, kutunun tabanındaki 1 cm'lik karelerin sayısıyla, yani santimetrekare cinsinden alanıyla aynıdır. Kutu 2 cm yüksekliğinde olduğu için 2 katman alır: $2 \times 12 = 24$ küp.

::: figure fig:cubv-layers {fig=s7-cubv-layers width=0.95}
(a) Uzunluğu 4 cm, genişliği 3 cm olan bir kutunun tek katmanı: 12 küp. (b) Birincinin üzerinde gri renkli ikinci katman: 24 küp. (c) Uzunluğu 4 cm, genişliği 3 cm, yüksekliği 2 cm olan kutu.
:::

Bu, uzunlukları santimetre cinsinden doğal sayı olan her kutu için geçerlidir. Uzunluk bir sıradaki küp sayısını, genişlik bir katmandaki sıra sayısını, yükseklik de katman sayısını verir.

::: proposition prop:cubv-box (Kutunun hacmi)
Uzunluğu $l$, genişliği $w$ ve yüksekliği $h$ olan bir kutunun hacmi şudur (üç uzunluk da aynı birimde):
$$V = l \times w \times h.$$
Kutunun taban yüzünün alanı $l \times w$ olduğu için hacim, aynı zamanda taban alanı çarpı yüksekliktir.
:::

$l$, $w$ ve $h$ harfleri İngilizce length (uzunluk), width (genişlik) ve height (yükseklik) sözcüklerinden gelir. Okul kitabınızda $a$, $b$ ve $h$ harflerini görebilirsiniz.

::: proof (Neden işe yarar)
Uzunlukları santimetre cinsinden doğal sayı alın. Uzunluk boyunca bir sırada 1 cm'lik $l$ küp vardır. Bir katmanda böyle $w$ sıra vardır, yani $l \times w$ küp vardır. Kutuda böyle $h$ katman vardır, yani $l \times w \times h$ küp vardır ve her küp $1\ \text{cm}^3$'tür. Uzunluklar ondalık gösterimse küpleri 1 mm'lik küpler gibi daha küçük küplere bölün ve aynı biçimde sayın. Kural değişmez.
:::

Sonucun birimi, uzunlukların biriminin küpüdür. Santimetre cinsinden uzunluklar santimetreküp, metre cinsinden uzunluklar metreküp verir.

::: example ex:cubv-60 (5 cm, 4 cm, 3 cm'lik bir kutu)
@fig:cubv-base-height içindeki resme bakın. Kutunun tabanı 5 cm'ye 4 cm'dir, yani alanı $5 \times 4 = 20\ \text{cm}^2$'dir ve bir katmanda 20 küp vardır. Kutu 3 cm yüksekliğinde olduğundan hacmi $20 \times 3 = 60\ \text{cm}^3$'tür. Tek kuralla: $V = 5 \times 4 \times 3 = 60\ \text{cm}^3$.
:::

::: figure fig:cubv-base-height {fig=s7-cubv-base-height width=0.8}
(a) 5 cm'ye 4 cm olan bir kutunun tabanı: 20 kare, yani bir katman 20 küptür. (b) Kutu 3 cm yüksekliğinde olduğu için 3 katman alır.
:::

Bir küpün üç uzunluğu da aynıdır. Ayrıtları $s$ olan bir küpün hacmi $V = s \times s \times s$'tür. Ayrıtları 5 cm olan bir küpün hacmi $5 \times 5 \times 5 = 125\ \text{cm}^3$'tür.

Üç uzunluğu istediğiniz sırayla çarpabilirsiniz, bu yüzden kolay bir sıra seçin. Ayrıtları 25 cm, 7 cm ve 4 cm olan bir kutu için önce $25 \times 4 = 100$, sonra $100 \times 7 = 700\ \text{cm}^3$ bulun.

@fig:cubv-room içindeki odanın hacmi $4 \times 3 \times 2.5 = 30\ \text{m}^3$'tür. Bu, @sec:cubv-cubic-units kısmındaki sayımın cevabıdır ve tek bir çarpmayla bulunur.

::: pitfall pit:cubv-mixed-units (Farklı birimlerdeki uzunluklar)
Bir kutu 2 m uzunluğunda, 50 cm genişliğinde ve 30 cm yüksekliğinde. Eren $2 \times 50 \times 30 = 3000$ yazıyor. Bu, metreyle santimetreyi karıştırır. Önce bütün uzunlukları aynı birimle yazın. Santimetre cinsinden: $200 \times 50 \times 30 = 300\,000\ \text{cm}^3$. Metre cinsinden: $2 \times 0.5 \times 0.3 = 0.3\ \text{m}^3$. İki cevap da aynı hacimdir, çünkü $0.3 \times 1\,000\,000 = 300\,000$.
:::

::: pitfall pit:cubv-add (Uzunlukları toplamak)
Kim, @fig:cubv-base-height içindeki kutunun üç uzunluğunu toplar: $5 + 4 + 3 = 12$. Bu hacim değildir. Uzunlukların toplamı bir uzunluktur, hacim ise küpleri sayar. Kutu, 20 küplük 3 katman alır, yani 60 küp alır.
:::

## Eksik bir uzunluk

Bir kutunun hacmini ve iki uzunluğunu biliyorsanız üçüncü uzunluğu bulabilirsiniz. @fig:cubv-missing (a) içindeki resme bakın. Bir kutu 6 cm uzunluğunda ve 5 cm genişliğinde, hacmi de $120\ \text{cm}^3$. Bir katmanda $6 \times 5 = 30$ küp vardır. Kaç katman 120 küp eder? $120 \div 30 = 4$. Demek ki kutu 4 cm yüksekliğindedir.

::: figure fig:cubv-missing {fig=s7-cubv-missing width=0.8}
(a) Uzunluğu 6 cm, genişliği 5 cm, hacmi 120 cm³ olan bir kutu. Yüksekliği kaçtır? (b) Hacmi 64 cm³ olan bir küp. Ayrıtı kaçtır?
:::

::: proposition prop:cubv-missing (Eksik bir uzunluk)
Bir kutunun hacmi $V$, uzunluğu $l$ ve genişliği $w$ ise yüksekliği şudur:
$$h = V \div (l \times w).$$
Sözle: yükseklik, hacmin taban alanına bölümüdür.
:::

::: proof (Neden işe yarar)
@prop:cubv-box gereğince $V = (l \times w) \times h$ olur. Bölme, çarpmanın ters işlemidir, bu yüzden $V \div (l \times w) = h$ olur.
:::

Bir küp için, kendisiyle üç kez çarpıldığında hacmi veren sayıyı bulmanız gerekir. @fig:cubv-missing (b) içindeki küpün hacmi $64\ \text{cm}^3$'tür. Ayrıtları sırayla deneyin: $3 \times 3 \times 3 = 27$ çok küçüktür, $4 \times 4 \times 4 = 64$ olur. Demek ki ayrıt 4 cm'dir.

::: check chk:cubv-layers
1. Uzunluğu 8 cm, genişliği 6 cm, yüksekliği 5 cm olan bir kutunun hacmini bulun.
2. Ayrıtları 10 cm olan bir küpün hacmini bulun.
3. Bir kutu 1.5 m uzunluğunda, 1 m genişliğinde ve 0.8 m yüksekliğinde. Hacmini metreküp cinsinden bulun.
4. Bir kutunun hacmi $96\ \text{cm}^3$. Tabanı 4 cm'ye 6 cm. Yüksekliği kaçtır?
:::
