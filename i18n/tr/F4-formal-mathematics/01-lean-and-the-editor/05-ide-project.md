---
title: İlk proje
source: content/F4-formal-mathematics/01-lean-and-the-editor/05-ide-project.md
source_hash: "ea184b63"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:ide-install kısmında `lake new my_project math` komutu, içinde bazı dosyalar olan bir klasör oluşturdu. Bu kısım her dosyanın ne yaptığını, Lake'in bir projeyi nasıl derlediğini ve bir projenin Lean'in ve Mathlib'in tam sürümünü neden adıyla belirttiğini anlatıyor.

## Bir projenin dosyaları

@fig:ide-project-tree projeyi, Mathlib indirildikten sonra Lake'in oluşturduğu hâliyle gösteriyor. Dosyalardan üçünü siz düzenlersiniz. Diğerlerini Lake yazar ya da onları yalnızca sürüm değiştirdiğinizde değiştirirsiniz.

::: figure fig:ide-project-tree {fig=f4-ide-project-tree width=1.0}
Mathlib'li yeni bir Lake projesinin klasörleri ve dosyaları. Düzenlediğiniz üç dosya kutu içine alınmıştır. `lake-manifest.json` dosyası ve `.lake` klasörü, Lake Mathlib'i indirirken oluşur. Bunları düzenlemeyin.
:::

`lean-toolchain` dosyasında tek bir satır vardır: araç zincirinin adı. Klasörü açtığınızda elan bu satırı okur ve Lean'in o sürümünü başlatır. Sürüm henüz kurulu değilse elan onu kurar.

```text
leanprover/lean4:v4.36.0
```

`lakefile.toml` dosyası Lake'e projenin ne olduğunu söyler. Aşağıda, komutun Lean `v4.36.0` ile yazdığı dosyanın son iki parçası var. Üstündeki parçalar projenin adını ve Lean için seçenekleri verir.

```text
[[require]]
name = "mathlib"
scope = "leanprover-community"
rev = "v4.36.0"

[[lean_lib]]
name = "MyProject"
```

`[[require]]` parçası, projenin `leanprover-community` hesabından Mathlib'e, `v4.36.0` sürümüyle ihtiyacı olduğunu söyler. Mathlib'in, Lean'in her sürümünün adını taşıyan bir etiketi vardır ve şablon, araç zincirinin adını taşıyan etiketi seçti. `[[lean_lib]]` parçası `MyProject` adlı bir kütüphaneyi adlandırır. Bu kütüphanenin dosyaları `MyProject.lean` ve `MyProject` klasöründeki dosyalardır.

`lake-manifest.json` dosyasını Lake yazar. Projenin ihtiyaç duyduğu her paket için Lake'in indirdiği tam commit'i kaydeder: Mathlib'i ve Mathlib'in ihtiyaç duyduğu paketleri. Bir etiket bir sürümü adlandırır, manifest ise o sürümün tam olarak hangi kaynak olduğunu söyler. Projeyi git'te tutuyorsanız manifesti de git'te tutun. O zaman projenizi indiren bir başkası tam sizin sürümlerinizi alır.

## Dosya içe aktaran dosyalar

`MyProject` kütüphanesi `MyProject.lean` dosyasından başlar. Başta tek satırı vardır: `import MyProject.Basic`. Yeni bir dosya, örneğin `MyProject/Odd.lean`, orada kendi satırına ihtiyaç duyar: `import MyProject.Odd`. Bir içe aktarmadaki noktalar klasörleri izler: `MyProject.Odd`, `MyProject/Odd.lean` dosyasıdır.

Bir dosya, projenin başka bir dosyasını aynı biçimde içe aktarabilir. `MyProject/Odd.lean` dosyası `import MyProject.Basic` ile başlıyorsa, `Basic.lean` dosyasının tanımladığı her adı kullanabilir. İçe aktarmalar bir döngü oluşturamaz: `Odd`, `Basic`'i içe aktarıyorsa `Basic`, `Odd`'u içe aktaramaz.

Projenin klasöründe çalıştırılan `lake build` komutu kütüphaneyi derler. Kütüphanenin her dosyasını, her dosyanın içe aktardığı dosyalardan sonra geldiği bir sırayla denetler. Her dosyanın sonucunu `.lake/build` klasörüne kaydeder ve bulduğu her hatayı ve uyarıyı yazdırır. Temiz bir `lake build`, bütün projenin doğru olduğunun testidir. Editör yalnızca açtığınız dosyaları denetler.

## Mathlib'in önbelleği

`import Mathlib` yazdığınız her seferde Lean, Mathlib'in kaynağını okumaz. Derlenmiş dosyaları okur: her Lean dosyası için bir `.olean` dosyası. Bu dosyalar tanımları ve ispatları Lean'in hızlı yüklediği bir biçimde tutar. Her `.olean` dosyası, Lean kaynak dosyasını denetlediğinde bir kez yapılır. @fig:ide-cache bunun Mathlib için ne anlama geldiğini gösteriyor.

::: figure fig:ide-cache {fig=f4-ide-cache width=1.0}
Mathlib'in kaynak olarak ve derlenmiş dosyalar olarak, bu kitabın sürümünde, ölçekli çizimi. 8712 kaynak dosyası 118 MB içinde 2 368 060 satır tutar. 8712 derlenmiş dosya 5.9 GB yer kaplar. `lake exe cache get` komutu derlenmiş dosyaları indirir, böylece bilgisayarınızın onları yapması gerekmez.
:::

Derlenmiş dosyaları yapmak için Lean'in Mathlib'in her ispatını denetlemesi gerekir. Bu, tek bir bilgisayarda uzun sürer. Mathlib projesi her sürümü kendi sunucularında bir kez denetler ve derlenmiş dosyaları web'e koyar. `lake exe cache get` komutu, manifestinizdeki tam commit için dosyaları indirir. Bu yüzden Mathlib sürümünü her değiştirdiğinizde onu çalıştırın. `lake build` Mathlib dosyalarını derlemeye başlarsa Ctrl+C ile durdurun ve önce `lake exe cache get` çalıştırın.

## Sürüm neden önemli

Mathlib her gün değişir. Yeni teoremler gelir, kütüphane daha iyi bir düzene kavuşunca eski adlar değişir. Mathlib'in bir sürümüyle çalışan bir ispat, bir sonrakiyle başarısız olabilir.

::: example ex:ide-renamed (Yeri değişen bir ad)
Bir vektör uzayının tabanı (A1, Bölüm 4) bu kitabın Mathlib'inde `Module.Basis` diye adlandırılır. Eski sürümler ona `Basis` diyordu. Bu kitabın sürümünde eski ad bilinmiyor.

```lean
#check @Module.Basis
```

```text
#check @Basis
```

```text
Unknown identifier `Basis`
```

Eski bir Mathlib için yazılmış bir dosya burada, matematiği hâlâ doğru olduğu hâlde, bilinmeyen bir tanımlayıcı hatasıyla başarısız olur. Mathlib, bir değişiklikten sonra eski adı çoğu zaman bir süre, yenisini adlandıran bir uyarıyla birlikte kullanımdan kaldırılmış bir takma ad olarak tutar. Sonra eski ad kaldırılır.
:::

Bu nedenle her proje sürümünü adlandırır, bu kitap da öyle yapar. Kitabın her listesi Lean `v4.36.0` ve Mathlib `v4.36.0` ile, yani 16 Kasım 2026 tarihli `fc4f59e5` commit'iyle denetlendi. Bu sürümü kullanırsanız her liste basıldığı gibi çalışır. Daha yeni bir sürümle listelerin çoğu hâlâ çalışır, diğerleri yeni bir ad ya da yeni bir adım ister.

Bir projeyi daha yeni bir sürüme taşımak için bunu bilerek ve tek adımda yapın. `lakefile.toml` içindeki etiketi ve `lean-toolchain` içindeki araç zincirini yeni sürüme değiştirin. Sonra yeni Mathlib'i indiren ve yeni bir manifest yazan `lake update` komutunu, ardından `lake exe cache get` komutunu çalıştırın. Son olarak `lake build` çalıştırın ve hataları ilkinden başlayarak tek tek düzeltin.

::: check chk:ide-project
1. Daha yeni bir Mathlib kullanmak için hangi dosyayı değiştirirsiniz ve Lake bunun üzerine hangi dosyayı değiştirir?
2. `MyProject/Sets/Basic.lean` dosyasını eklediniz. Onun için içe aktarma satırı nedir?
3. Bir arkadaşınız projenizi indirip `lake build` çalıştırıyor ve Lake binlerce dosya derlemeye başlıyor. Arkadaşınız neyi unuttu?
:::
