---
title: Russell paradoksu
source: content/F1-proofs/04-sets/07-russell-paradox.md
source_hash: "4d1525ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde kümeleri hep $\{x \in A \mid P(x)\}$ biçiminde, önceden elimizde olan bir $A$ kümesinin içinde oluşturduk. $A$'yı bırakıp $\{x \mid P(x)\}$ kümesini, yani $P$ özelliğine sahip bütün nesnelerin kümesini oluşturamaz mıyız? Gottlob Frege matematiğin temellerini bu kural üzerine kurdu. 1901'de Bertrand Russell bu kuralın bir çelişkiye götürdüğünü buldu ve Haziran 1902 tarihli bir mektupla Frege'ye bildirdi.

## Argüman

Kümelerin çoğu kendi elemanı değildir. $\{1, 2\}$ kümesi $\{1, 2\}$ kümesinin elemanı değildir, çünkü elemanları sayılardır. Ama her topluluk bir küme olsaydı bütün kümelerin kümesi de olurdu ve bu küme kendi elemanı olurdu. Böylece “$x \notin x$” özelliği anlamlı olur ve Russell bu özelliğe sahip kümelerin topluluğunu sordu:
$$ R = \{x \mid x \notin x\} . $$
$R$, $R$'nin elemanı mıdır? $R \in R$ ise $R$, $R$'nin elemanlarının özelliğine sahiptir, yani $R \notin R$. $R \notin R$ ise $R$ bu özelliğe sahiptir, yani $R \in R$. İki cevap da kendi değillemesine götürür.

::: theorem thm:russell (Russell paradoksu)
Her $x$ kümesi için “$x \in R$ ancak ve ancak $x \notin x$” koşulunu sağlayan bir $R$ kümesi yoktur.
:::

::: proof
Böyle bir $R$ kümesinin var olduğunu varsayalım. Özellik her $x$ kümesi için geçerlidir, bu yüzden $x = R$ için de geçerlidir: $R \in R$ ancak ve ancak $R \notin R$. “$P$ ancak ve ancak $P$ değil” biçimindeki bir önerme, $P$ doğru da olsa yanlış da olsa yanlıştır. Bu bir çelişkidir, bu yüzden böyle bir küme yoktur.
:::

::: lean thm:russell
:::

Teorem, Bölüm 3'teki türden bir çelişkiyle ispat örneğidir ve içinde hiçbir hile yoktur. Paradoks yalnızca her özelliğin bir küme verdiği beklentisindedir. Teorem, “$x \notin x$” özelliğinin küme vermediğini söyler.

Aynı mantığa sahip bir hikâye var. Bir köyde tek bir berber var ve berber, köyün kendini tıraş etmeyen bütün erkeklerini ve yalnızca onları tıraş ediyor. Berber kendini tıraş eder mi? Ediyorsa etmemesi, etmiyorsa etmesi gerekir. Çıkış yolu aynıdır: hiçbir köyde böyle bir berber yoktur.

## Köşegen

@fig:russell-table içindeki resim argümanı bir tablo olarak gösterir. $s_1, s_2, s_3, \dots$ gibi bazı kümeleri alın. $s_i \in s_j$ ise $i$ satırı ile $j$ sütununa 1, değilse 0 yazın. O zaman $j$ sütunu $s_j$ kümesinin elemanlarını listeler. Satır ve sütun numarasının aynı olduğu köşegen, hangi kümelerin kendi elemanı olduğunu söyler. $R$ topluluğunun sütunu, köşegenin her elemanını çevirince elde ettiğimiz sütun olurdu. Bu sütun, her $j$ için $j$ satırında $j$ sütunundan farklıdır. Yani $R$ tablodaki kümelerin hiçbiri değildir ve bu, kümelerin her tablosu için geçerlidir.

::: figure fig:russell-table {fig=f1-russell-table width=0.6}
Bir üyelik tablosu: $s_i$ satırı ile $s_j$ sütunundaki eleman, $s_i \in s_j$ ise 1'dir. Köşegen (işaretli) hangi kümelerin kendi elemanı olduğunu kaydeder. $R$ sütunu, 0 ile 1'in değiştirildiği köşegendir, bu yüzden $s_j$ satırında her $s_j$ sütunundan farklıdır.
:::

Aynı köşegen fikri Bölüm 10'da yeniden karşımıza çıkar. Orada Cantor teoremi, bir $A$ kümesinden $\mathcal{P}(A)$ üzerine hiçbir fonksiyonun olmadığını gösterir ve ispat bir köşegeni aynı biçimde çevirir.

## Matematik paradoksu nasıl önler

Russell paradoksuna iki cevap kullanılır ve ikisi de bu kitapta yer alır.

İlk cevap, Ernst Zermelo'nun 1908'de verdiği cevaptır. Onun aksiyomları, önceden elimizde olan bir $A$ kümesi için $\{x \in A \mid P(x)\}$ kümesine izin verir ama $\{x \mid P(x)\}$ kümesine izin vermez. Bu kural ayırma aksiyomudur: bir özellik bir kümenin içinden eleman seçebilir ama hiçbir yerden nesne toplayamaz. Sonra diğer aksiyomlar hangi kümelerin var olduğunu söyler: boş küme, $\mathbb{N}$, bir kümenin birleşimi ve kuvvet kümesi gibi. Ayırma ile birlikte Russell'in argümanı yararlı bir şey ispatlar: her $A$ kümesi için $\{x \in A \mid x \notin x\}$ kümesi $A$'nın elemanı değildir. Yani hiçbir küme bütün kümeleri içermez (@exr:sets-no-universal-set).

İkinci cevap, Russell'in kendisinin 1908'de önerdiği tip teorisidir. Her nesnenin bir tipi vardır, örneğin “doğal sayı”, “gerçek sayı” ya da “doğal sayılar kümesi” gibi ve “$T$ kümesi” tipindeki bir küme yalnızca $T$ tipindeki nesneleri tutar. O zaman $x \in x$ yanlış bir önerme değil, yazılamayan bir önermedir, çünkü $x$'in tipi hem $T$ hem de “$T$ kümesi” olamaz. Bu kitabın ispat asistanı Lean bir tip teorisinde çalışır. Orada doğal sayılar kümesinin tipi `Set ℕ`'dir ve bu, doğal sayıların bir özelliğiyle aynı şeydir.

Uygulamada iki cevap da bu bölümün alışkanlığıyla uyuşur. Kurduğumuz her küme, önceden elimizde olan bir kümenin içinde yaşar: $\mathbb{R}$ içinde bir sayı kümesi, $A \times B$ içinde bir ikili kümesi, $\mathcal{P}(A)$ içinde bir alt kümeler kümesi. O zaman hiçbir paradoks ortaya çıkamaz. Mantık ve matematiğin temelleri cildi, Zermelo'nun aksiyomlarına ve tip teorisine ayrıntılı olarak geri döner.

::: check chk:sets-russell
1. @fig:russell-table içindeki tabloda $s_2 \in s_2$ mi? $s_2$, $R$ topluluğunun elemanı mıdır?
2. $A = \{\varnothing, \{\varnothing\}\}$ olsun. $\{x \in A \mid x \notin x\}$ kümesini bulun ve bunun $A$'nın elemanı olmadığını kontrol edin.
3. Hikâyedeki berberin bir kadın olduğunu ve kuralın yalnızca köyün erkeklerinden söz ettiğini varsayın. Şimdi neden çelişki yoktur?
:::
