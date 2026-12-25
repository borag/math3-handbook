---
title: Parçalar ve bütün
source: content/S9-ratio-and-rate/01-ratio/02-part-and-whole-ratios.md
source_hash: "918677b8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai bir duvar için yeşil boya karıştırıyor. Her 3 kutu sarı boya için 2 kutu mavi boya kullanıyor. Mavinin sarıya oranı $2 : 3$'tür. Peki yeşil boyanın ne kadarı mavidir? @fig:rat-paint karışımı iki biçimde gösteriyor.

::: figure fig:rat-paint {fig=s9-rat-paint width=1}
Mavi ve sarıdan, $2 : 3$ oranıyla yapılan yeşil boya. (a) Şeritler: 2 kutu mavi ve 3 kutu sarı, 5 kutu yeşil boya yapar. (b) Aynı 5 kutu tek bir şeritte: 5 eşit parçanın 2'si mavidir.
:::

\(a) resmindeki iki şerit toplam 5 eşit kutu yapar. Bunları (b) resmindeki gibi tek bir şeritte birleştirin: şerit, yeşil boyanın tamamıdır. 5 eşit parçasının 2'si mavidir. Demek ki mavi boya, yeşil boyanın $\tfrac{2}{5}$'sidir. Sarı boya ise $\tfrac{3}{5}$'üdür.

## İki çeşit oran

$2 : 3$ oranı karışımın bir parçasını öbür parçasıyla karşılaştırır. $2 : 5$ oranı ise bir parçayı bütün karışımla karşılaştırır. İkisi de orandır ve ikisi de yararlıdır, ama farklı şeyler söylerler.

::: definition def:rat-part-ratios (Parçanın parçaya ve parçanın bütüne oranı) {lean="none: names for two uses of a ratio in a story, not statements"}
Bir bütün, iki ya da daha fazla parçadan oluşur. Bir parçayı başka bir parçayla karşılaştıran orana **parçanın parçaya oranı** denir. Bir parçayı bütünle karşılaştıran orana **parçanın bütüne oranı** denir.
:::

Parçanın parçaya oranında bütün yoktur. Parçanın bütüne oranında ise ikinci terim her zaman bütündür. Boyada $2 : 3$ parçanın parçaya oranıdır, $2 : 5$ ve $3 : 5$ ise parçanın bütüne oranıdır.

::: example ex:rat-class-ratios (Bir öğrenci grubu)
28 öğrencilik bir grupta 12 kız ve 16 erkek var, @fig:rat-class içindeki gibi.

- Kızların erkeklere oranı $12 : 16$'dır. Bu, parçanın parçaya oranıdır.
- Erkeklerin kızlara oranı $16 : 12$'dir. Bu da parçanın parçaya oranıdır, yalnızca sırası farklıdır.
- Kızların bütün gruba oranı $12 : 28$'dir. Bu, parçanın bütüne oranıdır.
- Erkeklerin bütün gruba oranı $16 : 28$'dir. Bu da parçanın bütüne oranıdır.
:::

::: figure fig:rat-class {fig=s9-rat-class width=0.8}
28 öğrencilik bir grup: 12 kız (koyu pul) ve 16 erkek (halka). Resimden $12 : 16$ gibi parçanın parçaya oranlarını ve $12 : 28$ gibi parçanın bütüne oranlarını okuyabilirsiniz.
:::

## Orandan kesire

Parçanın bütüne oranı, bir kesirle aynı karşılaştırmadır. Kızlar 28 öğrencinin 12'sidir, yani grubun $\tfrac{12}{28}$'sidir. S5'te $\tfrac{12}{28}$ kesrini $\tfrac{3}{7}$ diye yazmayı öğrendiniz: pay ile paydayı 4'e bölün. Demek ki kızlar grubun $\tfrac{3}{7}$'üdür.

Parçanın parçaya oranı, bütünün bir kesri değildir. Kızların erkeklere oranı $12 : 16$'dır, ama kızlar grubun $\tfrac{12}{16}$'si değildir. Onlar erkek sayısının $\tfrac{12}{16}$'sidir ve bu başka bir karşılaştırmadır. Parçanın parçaya oranından bütünün bir kesrini bulmak için önce terimleri toplayıp bütünü bulun.

::: proposition prop:rat-part-to-whole (Parçalardan bütünün kesirlerine)
Bir bütünün iki parçası $a : b$ oranındadır. O zaman birinci parça bütünün $\tfrac{a}{a + b}$'sidir, ikinci parça da bütünün $\tfrac{b}{a + b}$'sidir.
:::

::: proof
Birinci parçayı $a$ eşit kutu, ikinci parçayı aynı büyüklükte $b$ kutu olarak çizin. İki parça birlikte bütünü oluşturur, bu yüzden bütün $a + b$ eşit kutudur. Birinci parça bu $a + b$ eşit kutunun $a$ tanesidir ve bu, bütünün $\tfrac{a}{a + b}$ kesridir. Aynı şekilde ikinci parça $a + b$ kutunun $b$ tanesidir ve bu, bütünün $\tfrac{b}{a + b}$ kesridir.
:::

İki kesrin toplamı 1'dir, çünkü $\tfrac{a}{a + b} + \tfrac{b}{a + b} = \tfrac{a + b}{a + b} = 1$. İki parça birlikte bütündür.

::: example ex:rat-fruit-drink (Bir meyve suyu)
Bir içecekte portakal suyu ile mango suyu $3 : 5$ oranındadır. İçeceğin kaçta kaçı mango suyudur? 2 litre içecekte ne kadar mango suyu vardır?

Adım 1. Bütündeki kutu sayısını bulun. Parçalar 3 kutu ve 5 kutudur, yani bütün $3 + 5 = 8$ kutudur.

Adım 2. Kesri yazın. Mango suyu 8 kutunun 5'idir, yani içeceğin $\tfrac{5}{8}$'idir.

Adım 3. Miktarın bu kesre karşılık gelen kısmını bulun. 2 litre 2000 mL'dir ve 2000 mL'nin $\tfrac{1}{8}$'i 250 mL'dir. Bu yüzden 2000 mL'nin $\tfrac{5}{8}$'i $5 \times 250 = 1250$ mL'dir.

Adım 4. Cevabı yazın ve kontrol edin. 1250 mL mango suyu vardır, bu da 1.25 litredir. Portakal suyu $3 \times 250 = 750$ mL'dir ve $1250 + 750 = 2000$ mL eder.
:::

## Öbür yön: bütünden parçalara

Parçanın bütüne oranından parçanın parçaya oranına da dönebilirsiniz. 20 kalemlik bir kutuda 15 kalem mavi, diğerleri kırmızıdır. Mavi kalemlerin bütün kalemlere oranı $15 : 20$'dir. Kırmızı kalemler $20 - 15 = 5$ tanedir, yani mavinin kırmızıya oranı $15 : 5$'tir ve bu, $3 : 1$ ile aynı karşılaştırmadır. İkinci parça, bütünden birinci parçanın çıkarılmasıyla bulunur.

::: example ex:rat-from-whole (Filizlenen tohumlar)
Leo 40 tohum ekiyor ve bunların 30'u filizleniyor. Filizlenen tohumların filizlenmeyen tohumlara oranını yazın.

Adım 1. Öbür parçayı bulun. Bütün 40 tohumdur ve bir parça 30'dur, yani $40 - 30 = 10$ tohum filizlenmez.

Adım 2. Parçanın parçaya oranını sorudaki sırayla yazın: $30 : 10$, bu da $3 : 1$ ile aynıdır.

Adım 3. Cevabı sözle yazın. Filizlenen her 3 tohuma karşılık 1 tohum filizlenmez.
:::

::: pitfall pit:rat-part-as-fraction (Parçanın parçaya oranı, bütünün bir kesri değildir)
Boyada mavi ile sarı $2 : 3$ oranındadır. Leo şöyle diyor: “Demek ki boyanın $\tfrac{2}{3}$'si mavidir.” Bu yanlıştır. Mavi, 3 kutunun değil 5 kutunun 2'sidir, yani boyanın $\tfrac{2}{5}$'sidir. İddiayı deneyin: mavi boyanın $\tfrac{2}{3}$'si olsaydı sarı geri kalan $\tfrac{1}{3}$ olurdu ve mavi sarının iki katı olurdu. Oysa $2 : 3$ oranı, mavinin sarıdan az olduğunu söyler. Bir kesir yazmadan önce şunu sorun: bütün nedir ve kaç kutudur?
:::

::: check chk:rat-part-whole
1. Bir torbada 5 kırmızı ve 7 yeşil şeker var. Kırmızı şekerlerin yeşil şekerlere, kırmızı şekerlerin bütün şekerlere ve yeşil şekerlerin bütün şekerlere oranını yazın.
2. Bir kuruyemiş karışımında badem ile yer fıstığı $1 : 4$ oranındadır. Karışımın kaçta kaçı bademdir?
3. Bir sınıfta öğrencilerin $\tfrac{3}{5}$'ü okula yürüyerek gidiyor, diğerleri otobüse biniyor. Yürüyenlerin otobüse binenlere oranını yazın.
:::
