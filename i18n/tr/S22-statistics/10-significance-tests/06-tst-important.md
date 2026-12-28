---
title: "Anlamlı olmak, önemli olmak demek değildir"
source: content/S22-statistics/10-significance-tests/06-tst-important.md
source_hash: "ef388e2c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Günlük konuşmada “anlamlı” sözcüğü “büyük” ya da “dikkate değer” demektir. İstatistikte ise yalnızca “şansla açıklanması zor” demektir. Bu kısım, iki anlamın birbirinden ayrıldığı üç durumu gösteriyor.

## Büyük örneklemler küçük etkileri bulur

::: example ex:tst-million (Bir milyon atış)
Bir madenî para $n = 1\,000\,000$ kez atılıyor ve 501 000 kez tura geliyor. Yani $\hat{p} = 0.501$. $H_0\colon p = 0.5$ altında standart hata $\sqrt{0.25/1\,000\,000} = 0.0005$ olur ve $z$ şudur:
$$ z = \frac{0.501 - 0.5}{0.0005} = 2 . $$
İki yönlü p-değeri $2\bigl(1 - \Phi(2)\bigr) \approx 0.046$'dır, yani %5 düzeyinde anlamlıdır. Ama $p$ için %95'lik aralık $0.501 \pm 1.96 \cdot 0.0005$ olup 0.50002 ile 0.50198 arasındadır. Paranın hilesiz bir paradan farkı en fazla 0.2 yüzde puandır. Bu fark, yazı tura atan hiç kimse için önemli değildir.
:::

$z$ istatistiği, farkın standart hataya bölümüdür. Standart hata, @prop:sdi-square-root gereğince $\frac{1}{\sqrt{n}}$ gibi küçülür. Bu yüzden sabit bir $\hat{p} - p_0 \neq 0$ farkı için $|z|$ değeri $\sqrt{n}$ gibi büyür. Yeterli veriyle her fark, ne kadar küçük olursa olsun, anlamlı hâle gelir. Bir p-değeri kanıtın gücünü ölçer, etkinin büyüklüğünü ölçmez.

O hâlde yalnızca p-değerini değil, etkinin büyüklüğünü de Bölüm 9'daki gibi bir güven aralığıyla bildirin. Böylece okuyucu etkinin önemli olup olmadığına karar verebilir.

::: pitfall
Tersi de olur. Küçük bir çalışma, standart hata büyük olduğu için anlamlı olmayan büyük bir etki bulabilir. Küçük bir çalışmada “anlamlı değil” sonucu “etki yok” demek değildir. Kısım 5'teki gibi, çalışmanın gücünün düşük olduğu anlamına gelebilir.
:::

## Çok sayıda test

Bir araştırmacının 20 yiyeceği baş ağrısıyla ilişki açısından test ettiğini ve hiçbirinin gerçekte bir ilişkisi olmadığını düşünün. Her testin düzeyi 0.05'tir. En az bir testin anlamlı çıkma olasılığı nedir?

::: proposition prop:tst-many (Çok sayıda test)
Her biri $\alpha$ olasılıkla birinci tür hata yapan $k$ bağımsız test yapılsın ve her sıfır hipotezi doğru olsun. O zaman en az bir testin anlamlı sonuç verme olasılığı $1 - (1 - \alpha)^k$'dır.
:::

::: proof
Her test $1 - \alpha$ olasılıkla anlamlı çıkmaz. $\alpha$ düzeyindeki testler için bu, @prop:tst-type-one gereğince yaklaşık olarak geçerlidir. Testler bağımsız olduğu için $k$ testin hepsinin anlamlı çıkmama olasılığı $(1 - \alpha)^k$ çarpımıdır. “En az biri anlamlı” olayı, “hiçbiri anlamlı değil” olayının tümleyenidir, bu yüzden olasılığı $1 - (1 - \alpha)^k$'dır.
:::

0.05 düzeyinde 20 test için bu olasılık $1 - 0.95^{20} \approx 0.64$'tür. Yani hiçbir yiyeceğin etkisi olmasa bile “anlamlı” bir yiyecek çıkması, çıkmamasından daha olasıdır. @fig:tst-many içindeki resim, 1 ile 30 arasındaki test sayıları için bu olasılığı gösteriyor.

::: figure fig:tst-many {fig=s22-tst-many width=1}
Her sıfır hipotezi doğru olduğunda, 0.05 düzeyindeki $k$ bağımsız testten en az birinin anlamlı çıkma olasılığı. Bir test için 0.05, 5 test için 0.23, 20 test için 0.64'tür.
:::

::: pitfall
Kaç test yaptığını söylemeden, birçok testten yalnızca bir anlamlı sonucu bildiren bir çalışma yanıltabilir. Kaç karşılaştırma yapıldığını sorun. Bu yolla bulunan bir sonucu yeniden test etmek için yeni verilerle yeni bir çalışma gerekir.
:::

## Bir testin göremedikleri

Bir test yalnızca şans hatasını ölçer. Verilerin rastgele bir örneklem olduğunu ya da grupların rastgele oluşturulduğunu varsayar. Örneklemde [[selection-bias|seçim yanlılığı]] ya da [[nonresponse-bias|yanıtsızlık yanlılığı]] varsa küçük bir p-değeri bunu düzeltmez. Veriler bir [[observational-study|gözlemsel çalışmadan]] geliyorsa anlamlı bir fark, aklımızdaki nedenden değil, bir [[confounding-variable|karıştırıcı değişkenden]] kaynaklanabilir. Bir test yalnızca “sonuç yalnız şansla zor açıklanır” der. Nedenini söylemez.

::: check chk:tst-important
1. 50 000 öğrencilik bir çalışma, kahvaltı eden öğrencilerin 100 puanlık bir testte 0.3 puan daha yüksek aldığını ve $p = 0.001$ olduğunu buluyor. Etki anlamlı mı? Önemli mi?
2. On bağımsız test 0.05 düzeyinde yapılıyor ve on sıfır hipotezinin hepsi doğru. En az bir testin anlamlı çıkma olasılığı nedir?
3. Bir güven aralığı neden çoğu zaman bir p-değerinden daha yararlıdır?
:::
