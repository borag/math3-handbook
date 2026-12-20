---
title: İspat nedir
source: content/F1-proofs/03-proofs/01-what-a-proof-is.md
source_hash: "260ee535"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir mahkemede tanık “Ben gördüm” diyebilir ve hâkim tanığa inanıp inanmayacağına karar vermek zorundadır. Matematikte kimsenin kimseye inanması gerekmez. Bir ispat her adımı gerekçesiyle birlikte verir ve her okuyucu her adımı kontrol edebilir. Bütün adımlar kontrolden geçtiğinde önerme doğrudur ve doğru kalır. Bu kısım, bir adımın nelerden yararlanabileceğini anlatır.

## Aksiyomlar, tanımlar ve teoremler

Bir gerekçe zinciri bir yerden başlamak zorundadır. Her gerekçe daha önceki bir gerekçeye ihtiyaç duyarsa zincir hiç başlamaz. Bu yüzden matematik, ispatlamadığı birkaç ilk önermeyi belirler. **Aksiyom** (axiom), bir başlangıç noktası olarak ispatsız kabul ettiğimiz önermedir.

Bu kitapta aksiyomlar, okuldan bildiğiniz cebir kurallarıdır: tam sayılar ve gerçek sayılar için geçerli kurallar. İşte bunlardan bazıları. Her $a$, $b$ ve $c$ sayısı için:

1. $a + b = b + a$ ve $ab = ba$ (değişme yasaları);
2. $(a + b) + c = a + (b + c)$ ve $(ab)c = a(bc)$ (birleşme yasaları);
3. $a(b + c) = ab + ac$ (dağılma yasası);
4. $a + 0 = a$, $a \cdot 1 = a$ ve $a + (-a) = 0$.

N1, gerçek sayıları kısa bir aksiyom listesinden yeniden başlatır. Burada okul kurallarını olduğu gibi kullanırız.

Bir tanım, bir düşünceye ad verir ve bu adın hangi durumlarda geçerli olduğunu tam olarak söyler. Örneğin @sec:direct-proof kısmında çift tam sayı tanımlanır. Tanımdan sonra “$n$ çifttir” ifadesi tam olarak tanımın söylediği anlama gelir, daha fazlasına değil. Bir ispatta bir sözcüğü istediğiniz an tanımıyla, tanımı da sözcükle değiştirebilirsiniz.

İspatı olan bir önermeye **teorem** (theorem) denir. Bir teorem ispatlandıktan sonra, sonraki ispatlar onu gerekçe olarak kullanabilir. Daha küçük teoremlere çoğu zaman önerme denir. Lemma, daha büyük bir teoreme giden adım olarak kullanılan bir teoremdir. Sonuç, kendisinden önceki teoremden kolayca çıkan bir teoremdir. Bu dört sözcük bir sonucun ne kadar önemli olduğunu söyler, ne kadar doğru olduğunu değil.

::: definition def:proof (İspat)
Bir önermenin **ispat**ı (proof), o önermeyle biten sonlu bir önerme listesidir. Listedeki her önerme bir aksiyomdur, bir tanımdır, daha önce ispatlanmış bir teoremdir, önermenin bir hipotezidir ya da listede kendisinden önce gelen önermelerden bir mantık kuralıyla çıkar.
:::

::: lean def:proof
:::

Mantık kuralları, Bölüm 1 ve 2'deki kurallardır: modus ponens, denklik yasaları ve niceleyiciler için kurallar. Bir kitaptaki ispat her kuralı adıyla saymaz. Adımları cümlelerle yazar ve okuyucunun zahmetsizce tamamlayabileceği adımları atlar. Yine de her adım, sizin de tamamlayabileceğiniz bir adım olmalıdır.

::: example ex:pf-chain (Bir gerekçe zinciri)
Her $a$ ve $b$ gerçek sayısı için $(a + b)^2 = a^2 + 2ab + b^2$ olduğunu ispatlayalım. Her adımın gerekçesi sağ tarafta yazılıdır:

1. $(a + b)^2 = (a + b)(a + b)$, karenin tanımı;
2. $= (a + b)a + (a + b)b$, dağılma yasası;
3. $= a^2 + ba + ab + b^2$, dağılma yasası ve değişme yasası, iki kez;
4. $= a^2 + ab + ab + b^2$, $ba = ab$ değişme yasası;
5. $= a^2 + 2ab + b^2$, çünkü dağılma yasasına göre $ab + ab = 1 \cdot ab + 1 \cdot ab = (1 + 1)ab$.

Her satır yalnızca kendisinden önceki satırı ve bir kuralı kullanır. Bu formülü okulda öğrendiniz. Şimdi onun yalnızca denediğiniz sayılar için değil, bütün sayılar için neden geçerli olduğunu biliyorsunuz.
:::

## Bir ispatın biçimi

Teoremlerin çoğu “$P$ ise $Q$” biçimindedir ve önünde sıklıkla “her” bulunur. $P$ önermesi hipotez, $Q$ ise hükümdür. Böyle bir önerme için birkaç standart ispat biçimi vardır. @fig:pf-proof-shapes içindeki resim bunlardan dördünü gösterir; sonraki kısımlar onları tek tek ele alır.

::: figure fig:pf-proof-shapes {fig=f1-proof-shapes width=0.95}
“$P$ ise $Q$” önermesinin ispatının dört biçimi. (a) Doğrudan: $P$'den başlayın ve $Q$'ya varın. (b) Karşıt ters: $\neg Q$'dan başlayın ve $\neg P$'ye varın. (c) Çelişki: $P$ ve $\neg Q$'dan birlikte başlayın ve yanlış bir önermeye varın. (d) Durumlar: $P$'yi durumlara ayırın ve her durumda $Q$'ya varın.
:::

“Her” içeren bir önermenin ispatı, @sec:for-all-there-exists kısmındaki gibi, keyfî bir nesneyle başlar. “$n$ bir tam sayı olsun” demek şu anlama gelir: $n$ belirli bir tam sayıdır ve ispat onun hakkında, tam sayı olması dışında hiçbir şey kullanmaz. Böylece ispat her tam sayı için aynı biçimde işler. “Vardır” içeren bir önermenin ispatı bir tanık verir ve onu kontrol eder.

::: pitfall pit:pf-examples-not-proof (Örnekler ispat değildir)
Örneklerin kontrolü, sonsuz sayıda nesne hakkındaki bir önermeyi ispatlamaz. Size bir tahmin verebilir ve önermenin neden geçerli olabileceğini gösterebilir. Ama ispat keyfî bir nesneyi ele almalıdır. Bir milyar kontrol bile sonsuz sayıda durumu kontrolsüz bırakır.
:::

::: remark rem:pf-how-to-read (Bir ispat nasıl okunur)
Bir ispatı elinizde kalemle okuyun. Her cümleden sonra şunu sorun: bu adımın gerekçesi nedir? Bir tanım mı, bir aksiyom mu, daha önceki bir teorem mi, yoksa bir hipotez mi? Gerekçeyi adlandıramıyorsanız, adlandırana kadar eksik adımları kenara yazın. Bu biçimde kontrol ettiğiniz bir ispat sizindir.
:::

::: check chk:pf-what
1. @ex:pf-chain örneğinde hangi satır “$a$ ve $b$ gerçek sayılardır” hipotezini kullanıyor? Tam sayılar için ne değişirdi?
2. “İki tek sayının toplamı çifttir, çünkü $1 + 3 = 4$, $3 + 5 = 8$ ve $5 + 7 = 12$” cümlesi bir ispat mıdır? Neden ya da neden değil?
3. “Bir üçgenin bir dik açısı varsa diğer iki açısının toplamı $90°$ olur” önermesinin hipotezini ve hükmünü söyleyin.
:::
