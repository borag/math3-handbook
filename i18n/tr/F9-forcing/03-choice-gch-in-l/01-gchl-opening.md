---
title: Bir gerçek sayı ne zaman ortaya çıkar?
source: content/F9-forcing/03-choice-gch-in-l/01-gchl-opening.md
source_hash: "bd10477d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbf{V} = \mathbf{L}$ olduğunu varsayalım. O zaman her kümenin bir doğum günü vardır: $L_\alpha$ hiyerarşisinde ortaya çıktığı aşama. Bu, doğal sayılardan oluşan bir küme için de geçerlidir. Böyle bir kümenin en son doğum günü ne zamandır?

Bu bölümde *gerçek sayı*, başka bir şey söylemedikçe, $\omega$'nın bir alt kümesidir. Bütün gerçek sayıların kümesi $\mathcal{P}(\omega)$'dır ve kardinali $\mathfrak{c} = 2^{\aleph_0}$'dır (@prop:crd-continuum).

## Sonu gelmeyen yeni gerçek sayılar

Sayılardan oluşan sonlu kümeler $L_\omega = V_\omega$ içindedir. İlk sonsuz kümeler $L_{\omega + 1}$ içinde gelir: çift sayılar, asal sayılar ve aritmetiğin tanımlayabildiği bütün diğer kümeler (@prop:cstr-arithmetical). $L_{\omega + 2}$ içinde, aritmetiğin doğru cümlelerinin kodlarının kümesi $\mathrm{Tr}$'yi buluruz. Bu küme $L_{\omega + 1}$ içinde değildi.

Sayalım. Sonsuz bir $\alpha$ ordinali için $L_\alpha$ aşamasının büyüklüğü $|\alpha|$'dır (@prop:cstr-levels). Demek ki sayılabilir bir $\alpha$ için $L_\alpha$ aşaması sayılabilirdir ve yalnızca sayılabilir sayıda gerçek sayı içerir. Cantor teoremi gereğince $\mathcal{P}(\omega)$ sayılabilir değildir. Demek ki her sayılabilir aşamadan sonra hâlâ eksik olan bir gerçek sayı vardır ve bu sayı daha sonra gelmelidir.

Ne kadar sonra? Bu sayım iki durumu açık bırakır.

1. Her gerçek sayı sayılabilir bir aşamada gelir. O zaman $\omega_1$'in altında tekrar tekrar yeni gerçek sayılar gelir ve $\omega_1$'de ya da daha sonra hiçbir yeni gerçek sayı gelmez.
2. En az bir gerçek sayı ancak $\omega_1$ aşamasından sonra gelir. O zaman bu sayı, $\aleph_1$ tane sayılabilir aşamanın hiçbirinde değildir.

Bir gerçek sayının tanımı parametreler kullanabilir. Bu yüzden ikinci durum saçma değildir. Büyük bir aşama alın, örneğin $\alpha = \omega_5 + 7$ olmak üzere $L_\alpha$ aşamasını. $L_\alpha$ üzerindeki bir formül, $L_\alpha$ içindeki sayılamaz kümelerden söz edebilir ve onların yardımıyla doğal sayılardan oluşan bir küme tanımlayabilir. Sayılardan oluşan bu küme neden sayılabilir bir aşamada da tanımlanabilir olsun?

## Cevap neyi belirler

Durum 1'de bütün gerçek sayılar $L_{\omega_1}$ içindedir. Bu kümenin yalnızca $\aleph_1$ elemanı vardır. Demek ki $\mathfrak{c} \le \aleph_1$ olur ve [[continuum-hypothesis|süreklilik hipotezi]] doğrudur (@def:cof-ch). Durum 2'de $\mathfrak{c}$ hakkında hiçbir şey bilmezdik.

Aynı soru bir basamak yukarıda da vardır. $\omega_1$'in bir alt kümesi bir aşamada ortaya çıkar. Bunların hepsi $\omega_2$ aşamasından önce ortaya çıkıyorsa, sayıları en çok $\aleph_2$'dir ve $2^{\aleph_1} = \aleph_2$ olur. Demek ki bütün sonsuz $\kappa$ kardinalleri için iyi bir cevap, [[generalized-continuum-hypothesis|genelleştirilmiş süreklilik hipotezi]]nin tamamını (@def:cof-gch) $\mathbf{V} = \mathbf{L}$ varsayımı altında ispatlardı.

Gödel bu cevabı 1938'de buldu. Fikir kısadır ve bu bölümün ana aracıdır. Bir gerçek sayı ilk kez büyük bir $L_\delta$ dünyasında ortaya çıkabilir. Bu dünyanın, aynı cümlelerin doğru olduğu ve o gerçek sayıyı içeren sayılabilir bir $X$ parçasını seçeriz. Sonra $X$'i hiç boşluk kalmayacak şekilde sıkıştırırız. Gerçek sayı değişmez ve küçük dünya yine aşamalardan biridir.

::: check chk:gchl-opening
1. $\mathbf{L}$ içindeki her gerçek sayının $L_\alpha$ içinde olduğu sayılabilir bir $\alpha$ var mıdır? $\mathbf{V} = \mathbf{L}$ olduğunu varsayın.
2. $L_{\omega_1}$ en çok kaç gerçek sayı içerir?
3. $L_{\omega + 1}$ aşaması sayılabilir sayıda gerçek sayı içerir. Bu, formüllerin yalnızca sayılabilir sayıda olmasından çıkar mı? Peki ya parametreler?
:::
