---
title: Mathlib nedir
source: content/F4-formal-mathematics/05-mathlib-layout/01-mlib-what.md
source_hash: "7c1ab8b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kütüphanesi olmayan bir ispat asistanı ispatları denetleyebilir, ama her kullanıcı önce gerçek sayıları tanımlamak, aritmetiğin yasalarını ispatlamak ve doğrusal cebiri baştan kurmak zorunda kalır. Kütüphane bu işi bir kez, bütün kullanıcılar için yapar.

**Mathlib**, Lean 4'ün matematik kütüphanesidir. GitHub üzerinde tek bir depodur, gönüllülerden oluşan bir topluluk tarafından yazılır ve gözden geçirilir. Tanımları, ispatlarıyla birlikte teoremleri ve taktikleri içerir. Bu kitabın math3-lean projesi Mathlib'in sabit bir sürümüne, yani sabitlemeye bağlıdır: `v4.36.0` etiketi, 2026-11-16 tarihli `fc4f59e5` commit'i. Bu bölümdeki her sayı sabitlemede sayılmıştır.

## Ne kadar büyük

Bir Lean programı ortamı okuyabilir. Ortam, içe aktarmaların getirdiği bütün bildirimlerin tablosudur. Aşağıdaki program, adı `Mathlib` ile başlayan modüllerin bildirimlerini sayar. Lean'in kendi kullanımı için ürettiği adları, örneğin bir `match` ifadesinin yardımcı tanımlarını da atlar:

```lean
open Lean in
#eval show CoreM Unit from do
  let env ← getEnv
  let mut thms := 0
  let mut defs := 0
  let mut other := 0
  for (n, c) in env.constants.map₁.toList do
    if n.isInternalDetail then continue
    let some i := env.getModuleIdxFor? n | continue
    unless (`Mathlib).isPrefixOf env.header.moduleNames[i.toNat]! do continue
    match c with
    | .thmInfo _ => thms := thms + 1
    | .defnInfo _ => defs := defs + 1
    | _ => other := other + 1
  IO.println s!"theorems {thms}, definitions {defs}, other {other}"
```

```text
theorems 272821, definitions 76734, other 13664
```

Diğer bildirimler tümevarımsal tipler, kurucular, özyineleyiciler ve aksiyomlardır. Bir tip sınıfı örneği de tanım sayılır. Ortamdaki 11 125 modülün 8713'ü Mathlib'e aittir: `Mathlib` klasöründeki 8712 dosya ve diğerlerinin hepsini içe aktaran `Mathlib.lean` dosyası. Dosyalar, yorumlar ve boş satırlarla birlikte 2 368 060 satırdır. Mathlib'in sabitlemeye kadarki git geçmişinde 877 yazar adı altında commit vardır.

## Nasıl büyüdü

Mathlib 2017 yazında başladı. O zaman Lean 3'ün temel kütüphanesinin büyük bir bölümü, sistemin deposundan çıkıp yeni bir depoya taşındı. Başlangıçta Carnegie Mellon Üniversitesi'nden Mario Carneiro ve Johannes Hölzl onu yönetti [@mathlib2020]. İki yıl sonra yorumlar ve boş satırlar hariç 140 000 satır koda, 73 katkıcıya ve 11 bakımcıya ulaşmıştı.

Lean 4, Lean 3 ile uyumlu değildir, bu yüzden kütüphanenin taşınması gerekti. Topluluk, Lean 3 dosyalarını çeviren mathport adlı bir araç yazdı ve insanlar çıktısını dosya dosya düzeltti. Bu çalışma 2022 sonbaharında eşgüdümlü bir çabaya dönüştü [@baanen2025] ve taşıma 2023-07-16 tarihinde tamamlanmış ilan edildi [@mathlibport2023]. Taşımadan sonra çalışma Mathlib 4'te sürdü ve artık mathlib3 diye anılan Lean 3 kütüphanesi arşivlendi. @fig:mlib-growth iki kütüphaneyi gösteriyor.

::: figure fig:mlib-growth {fig=f4-mlib-growth width=0.8}
mathlib3 ve Mathlib 4'teki Lean satırları, yorumlar dahil, 2017'den sabitlemeye kadar. İki deponun git geçmişinden altı ayda bir sayılmıştır. Bant, taşıma dönemidir. Dosyalar iki kütüphanede de bulunduğu için iki eğri orada çakışır.
:::

## Tek kütüphane

Bir kütüphane, üzerine birçok ayrı projenin eklendiği küçük bir çekirdek olabilir. Mathlib öbür yolu seçti. Mathlib üzerine yazılan ilk makalenin yazarları, matematikçilerin projelerini genel bir temel kütüphanenin üzerine kurmak yerine “projelerini birbirleriyle ve mathlib'in kendisiyle bütünleştirdiklerini” yazar [@mathlib2020]. Gruplarla ilgili yeni bir sonuç, ayrı bir pakete değil, grupların klasörüne girer.

Tek kütüphanenin bir bedeli ve bir yararı vardır. Bedel: her değişiklik 8712 dosyanın hepsini doğru tutmak zorundadır ve temel bir dosyadaki değişiklik Lean'in binlerce dosyayı yeniden denetlemesine yol açar (Kısım 5.3). Yarar: her lemma tek bir yerde ve tek bir adla bulunur, doğrusal cebirdeki bir ispat da iki kütüphane arasında bir köprüye gerek kalmadan topolojideki bir lemmayı kullanabilir. Kısım 5.6 bu kurala geri döner.

## Bir değişiklik nasıl girer

Mathlib'e yapılan bir değişiklik @fig:mlib-review içindeki yolu izler. Yazar bir dal üzerinde çalışır ve GitHub'da bir pull request açar. Sürekli entegrasyon (CI) programı, değişiklikle birlikte bütün kütüphaneyi derler, Kısım 5.6'daki linter'ları ve testleri çalıştırır. Gözden geçirenler yorum yapar, yazar da onlar kabul edene kadar dalı değiştirir. Sonra bir bakımcı değişikliği onaylar. 2025'te Mathlib'in her biri bazı alanlardan sorumlu yaklaşık 30 bakımcısı vardı. Bakımcı olmayan bir gözden geçiren, birinden bakmasını istemek için “maintainer merge” yazabilir [@baanen2025]. Son adım, değişikliği güncel master dalının üzerinde yeniden derleyen ve yalnızca derleme başarılı olursa birleştiren bors adlı bir bottur.

::: figure fig:mlib-review {fig=f4-mlib-review width=1.0}
Mathlib'e yapılan bir değişikliğin yolu. CI, pull request'in her sürümünde kütüphaneyi derler, linter'ları ve testleri çalıştırır. Değişiklik isteği, yazarı dala geri gönderir. Bakımcı onayladıktan sonra bors botu değişikliği master'ın üzerinde bir kez daha derler ve birleştirir.
:::

2025 tarihli makale, aynı anda yaklaşık 1500 açık pull request olduğunu sayar [@baanen2025]. Her biri bir gözden geçirenin bakmasını bekler, bu yüzden bu bölümdeki kurallara uyan küçük bir pull request daha çabuk girer.

## Sabitleme

Mathlib her gün değişir ve bugün kullandığınız bir lemma gelecek ay yeni bir ad alabilir. Bu yüzden bir proje, math3-lean'in sabitlemesinde olduğu gibi tek bir sürümü sabitler ve yeni bir sürüme kendi seçtiği zamanda geçer. Bu kitaptaki kod listeleri sabitlemede derlenir. Sonraki bir sürümde çoğu yine derlenir, diğerleri değişikliği adıyla belirten bir iletiyle hata verir (Kısım 5.6).

::: check chk:mlib-what
1. Bu kısımdaki program, `isInternalDetail` değeri doğru olan adları neden atlıyor?
2. Teorem sayısı, tanım sayısının yaklaşık 3.5 katıdır. Bir matematik kütüphanesinin kuruluş biçiminden bir neden verin.
3. CI değişikliği derledikten sonra bors neden onu yeniden derliyor?
:::
