---
title: Sözcüklerle arama
source: content/F4-formal-mathematics/06-lemma-search/04-srch-words.md
source_hash: "da5ac1a2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Adla ya da kalıpla arama, önermenin sembollerini gerektirir. Bazen bir teoremi yalnızca kitaplardaki adıyla, örneğin “Cauchy ortalama değer teoremi” olarak bilirsiniz ve Mathlib'in onu nasıl yazdığını bilmezsiniz. O zaman sözcüklerle arayın.

## LeanSearch

LeanSearch, Mathlib için sözcüklerle çalışan bir arama motorudur ve Pekin Üniversitesi'nde geliştirilmiştir [@gao2024leansearch]. Yazarları, Mathlib'in her biçimsel önermesini bir dil modeliyle İngilizce, biçimsel olmayan bir önermeye çevirdi ve çiftleri bir veri tabanında sakladı. Bir sorgu önce yine bir dil modeliyle daha uzun ve daha kesin hâle getirilir, sonra biçimsel olmayan önermelerle sözcüklerinin değil anlamlarının benzerliğine göre karşılaştırılır. Böylece “Cauchy mean value theorem” sorgusu, adında bu sözcüklerden hiçbiri olmayan `exists_ratio_deriv_eq_ratio_slope` lemmasını bulur. Sabitlenmiş sürümde önermesi şudur:

```text
exists_ratio_deriv_eq_ratio_slope (f : ℝ → ℝ) {a b : ℝ} (hab : a < b) (hfc : ContinuousOn f (Set.Icc a b))
  (hfd : DifferentiableOn ℝ f (Set.Ioo a b)) (g : ℝ → ℝ) (hgc : ContinuousOn g (Set.Icc a b))
  (hgd : DifferentiableOn ℝ g (Set.Ioo a b)) : ∃ c ∈ Set.Ioo a b, (g b - g a) * deriv f c = (f b - f a) * deriv g c
```

Sözle ifade edilirse: $f$ ve $g$, $[a, b]$ üzerinde sürekli ve $(a, b)$ üzerinde türevlenebilir ise $(a, b)$ içinde $(g(b) - g(a))\, f'(c) = (f(b) - f(a))\, g'(c)$ olacak şekilde bir $c$ vardır. Bu, kitaplardaki teoremin bölme içermeyen bir biçimidir, bu yüzden $g'(c) \ne 0$ hipotezine gerek yoktur.

Kısım 6.3'teki `LeanSearchClient` kütüphanesi, dosyadan sözcüklerle bir sorgu gönderir:

```text
#leansearch "Cauchy mean value theorem."
```

Cevaplar, puan sırasıyla, adları içeren `#check` satırları olarak döner. Sözcüklerle yapılan bir arama, büyük olasılıkla doğru olan adayların bir listesini verir, bir ispat vermez. Her cevabı `#check` ile kontrol edin ve önermesini okuyun. Bir model, önermesi sorguya sözcük olarak yakın ama bir hipotezde farklı olan bir lemmayı yüksek sıraya koyabilir.

## Hizmetler gelir ve gider

Bir web hizmeti, birinin parasını ödediği ve çalışır tuttuğu bir sunucuya bağlıdır. Bu kitabın yazıldığı tarihte LeanSearch'ün web sayfası açılıyordu, ama her arama `Internal Server Error` ile, `#leansearch` komutu da `Could not parse response from LeanSearch server` ile başarısız oluyordu. Sözcüklerle çalışan daha eski bir motor olan Moogle kapandı. `LeanSearchClient` onun desteğini Ekim 2025'te kaldırdı. Üçüncü bir hizmet olan LeanStateSearch hedefin kendisini alır: sözcüksüz `#search` taktiği, o anki hedefi ona gönderir.

Bu yüzden kendi bilgisayarınızda çalışan, Kısım 6.1 ile 6.3 arasındaki yöntemleri öğrenin ve hizmetleri yardımcı olarak kullanın. Sırada gelen belgeler ve kaynak kod ise her zaman oradadır.

## Belgeler

Mathlib belgeleri, kaynaktan üretilen ve her modül için bir sayfası olan bir web sitesidir [@mathlib2026]. Sayfa, her bildirimi önermesi ve docstring'i ile, dosyadaki sırayla listeler. Adlar için bir arama kutusu vardır ve bu kutu bir adı herhangi bir parçasından bulur.

Her modül, dosyayı anlatan bir docstring ile başlar. İşte logaritma modülünün başı:

```text
# Real logarithm

In this file we define `Real.log` to be the logarithm of a real number. As usual, we extend it from
its domain `(0, +∞)` to a globally defined function. We choose to do it so that `log 0 = 0` and
`log (-x) = log x`.
```

Bu, Kısım 6.1'deki kuralın yazarların kendi sözleriyle söylenişidir: `Real.log`'un her gerçek sayıda bir değeri vardır. Pek çok modül docstring'inde, dosyanın önemli adlarını listeleyen “Main definitions” ve “Main statements” başlıkları vardır. Önce onları okuyun.

## Kaynak kod

Mathlib'in kaynak kodu projenizin içinde, `.lake/packages/mathlib` klasöründedir. Orada `grep` ile yapılan bir arama, her önermede ve her ispatta bir sözcüğü, dosya ve satırıyla birlikte bulur. Bu arama, adında önce `log` sonra `sub_one` geçen teoremleri listeler:

```text
$ cd .lake/packages/mathlib
$ grep -rnE "^theorem [a-z_]*log[a-z_]*sub_one" Mathlib | cut -d" " -f1-2
Mathlib/Analysis/SpecialFunctions/Log/Basic.lean:259:theorem log_lt_sub_one_of_pos
Mathlib/Analysis/SpecialFunctions/Log/Basic.lean:306:theorem log_le_sub_one_of_pos
Mathlib/RingTheory/PowerSeries/Log.lean:147:theorem subst_log_exp_sub_one
```

Kaynak, belgelerin göstermediğini gösterir: her lemmanın ispatını, yazarların yorumlarını ve onun yakınındaki lemmaları. Dosya `Real` ad alanında olduğu için kaynağın `Real.log x` değil `log x` yazdığına dikkat edin. Kaynakta tam adla yapılan bir arama onu kaçırır.

## İnsanlara sormak

Bütün aramalar başarısız olunca sorun. Lean topluluğunun Zulip adlı bir sohbet sunucusu vardır ve orada “X için kod var mı?” sorusuna ayrılmış bir kanal bulunur. Derlenen kısa bir dosya verin; dosyada önerme ve `sorry` olsun, böylece okuyan kişi onu editöre yapıştırabilir. Cevap çoğu zaman bir addır ya da Mathlib'in olguyu neden başka bir biçimde ifade ettiğinin açıklamasıdır.

::: check chk:srch-words
1. Sözcüklerle yapılan bir arama, adında sorgunun sözcüklerinden hiçbiri olmayan bir lemmayı neden bulabilir?
2. Mathlib'in kaynağı `log_le_sub_one_of_pos` yazar, belgeler ise `Real.log_le_sub_one_of_pos` yazar. Neden?
3. Hiçbir web hizmeti cevap vermediğinde yardımcı olan iki yer söyleyin.
:::
