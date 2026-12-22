---
title: Kurulum
source: content/F4-formal-mathematics/01-lean-and-the-editor/01-ide-install.md
source_hash: "0e829b57"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kâğıt üzerindeki bir ispatı okuyucusu kontrol eder. Bu kitapta ispatı bir program kontrol eder. Bu kısım programın ne tür bir program olduğunu, neyi kuracağınızı ve hiçbir şeyiniz yokken Lean'in kabul ettiği ilk dosyaya nasıl ulaşacağınızı anlatır.

::: definition def:ide-proof-assistant (İspat asistanı) {lean="none: a proof assistant is the system itself, not an object inside it"}
Biçimsel bir dilde yazılmış ispatları kontrol eden bilgisayar programına **ispat asistanı** (proof assistant) denir. Her tanım, önerme ve ispat, kesin kuralları olan bir dilde yazılır. Program her ispatın her adımını bir mantığın kurallarına göre, aksiyomlara kadar kontrol eder. Siz yazarken, geriye ispatlanacak ne kaldığını gösterir.
:::

Program ispatların çoğunu sizin için bulmaz. Fikirleri siz verirsiniz, program da bu fikirlerin bir ispat oluşturduğunu kontrol eder.

Lean 4 bu kitabın ispat asistanıdır [@demoura2021]. Aynı zamanda bir programlama dilidir ve Lean'in büyük bölümü Lean ile yazılmıştır. Bir Lean dosyası tanımları, önermeleri, ispatları ve programları içerebilir ve Lean hepsini aynı biçimde okur. Bölüm 2, bir ispatın ve bir programın neden aynı türden şeyler olabildiğini gösterir.

## Kuracağınız parçalar

Lean parçalar hâlinde gelir ve her parçanın kendi işi vardır. @fig:ide-toolchain bunları katmanlar olarak gösterir. Her katman altındakinin üzerinde durur.

- `elan`, Lean'in sürümlerini kurar ve her proje için doğru olanı seçer. elan'ı bir kez kurarsınız. Birkaç sürümü yan yana tutar.
- Araç zinciri, Lean'in bir sürümüdür. Bir dosyayı kontrol eden `lean` programını ve çok dosyalı bir projeyi derleyen `lake` programını içerir. Bir araç zincirinin `leanprover/lean4:v4.36.0` gibi bir adı vardır.
- Mathlib, Lean için matematik kütüphanesidir [@mathlib2020]. Lean'in parçası değildir. Onu kullanan her proje, projenin adını verdiği bir sürümden kendi kopyasını alır.
- Projeniz, kendi dosyalarınızı ve Lean ile Mathlib sürümlerini adlandıran iki küçük dosyayı içeren bir klasördür.

::: figure fig:ide-toolchain {fig=f4-ide-toolchain width=1.0}
Bir Lean projesinin altındaki dört katman. Alttan başlayarak: araç zincirlerini kuran ve seçen elan; Lean ve Lake içeren araç zinciri; Mathlib; ve projeniz. Sağda her katmanın sürümünü sabitleyen dosya var. Sürümler bu kitabın kullandıklarıdır.
:::

Bu parçaların üstünde editör durur. Lean, VS Code ve onun “Lean 4” eklentisiyle en iyi çalışır. Eklenti Lean'i arka planda başlatır, siz her yazdığınızda dosyanızı ona gönderir ve yanıtları gösterir: kodun altında hataları, ayrı bir bölmede ispatın durumunu.

## Bilgisayarınıza kurun

Aşağıdaki adımlar Lean projesinin resmî yönergelerini izler. Başlamadan önce değişiklikler için `lean-lang.org/install` sayfasına bakın.

1. VS Code'u `code.visualstudio.com` adresinden kurun.
2. VS Code'da “Extensions” görünümünü açın, “Lean 4” diye arayın ve yayıncısı `leanprover` olan eklentiyi kurun (kimliği `leanprover.lean4`).
3. Eklenti bir kurulum rehberi açar. Rehberi izleyin. Rehber elan'ı kurar, elan da bir araç zinciri kurar.

elan'ı elle kurmayı tercih ederseniz, Linux ve macOS için komut aşağıdadır. Windows için kurulum yönergelerinin kılavuz sayfası PowerShell komutunu verir.

```text
curl https://elan.lean-lang.org/elan-init.sh -sSf | sh
```

Kurulumdan sonra yeni bir terminal `elan`, `lean` ve `lake` komutlarını tanır. Bunu, varsayılan araç zincirinin sürümünü yazdıran `lean --version` ile kontrol edin.

## Mathlib'li bir proje

Kütüphanesiz Lean doğal sayıları, listeleri ve mantığı bilir ama gerçek sayıları, grupları ya da vektör uzaylarını bilmez. Bunlar için Mathlib gerekir ve Mathlib bir proje ister. Proje oluşturmanın resmî yolu, projenin duracağı klasörde çalıştırılan aşağıdaki komuttur.

```text
lake +leanprover-community/mathlib4:lean-toolchain new my_project math
cd my_project
lake exe cache get
```

İlk satır, elan'dan en yeni Mathlib'in kullandığı araç zincirini ister ve Lake'i bu araç zincirinden çalıştırır. `new` sözcüğü bir proje oluşturur, `my_project` projenin adıdır ve `math`, Mathlib'e bağlı bir proje için şablondur. Lake sonra Mathlib'in kaynağını projeye indirir. Son satır Mathlib'in derlenmiş hâlini indirir ve bu, birkaç gigabayt disk alanı tutar. @sec:ide-project projenin her dosyasının ne olduğunu ve derlenmiş hâlin neden indirmeye değdiğini anlatır.

Şimdi VS Code'u başlatın ve `my_project` klasörünü “Open Folder” ile açın. `MyProject/Basic.lean` dosyasını açın, içindeki satırı silin ve aşağıdaki iki satırı yazın.

```lean
import Mathlib

#eval 2 + 2
```

Sağda bir bölme açılır: infoview. İmleci son satıra koyun. Birkaç saniye sonra infoview `4` gösterir. İlk seferde daha uzun sürer, çünkü Lean Mathlib'in tamamını diskten yükler. `4` görüyorsanız her şey çalışıyor demektir.

::: pitfall pit:ide-open-folder (Dosyayı değil, klasörü açın)
Tek bir `.lean` dosyasını kendi başına açarsanız VS Code dosyanın hangi projeye ait olduğunu bilmez. O zaman Lean, Mathlib'siz varsayılan araç zincirini kullanır ve `import Mathlib` satırı hata verir. Her zaman projenin klasörünü, yani `lakefile.toml` dosyasını içeren klasörü açın. Proje klasörünün dışında yeni bir dosya oluşturduğunuzda da aynı hata gelir.
:::

## Web editörü

Lean'i hiçbir kurulum yapmadan deneyebilirsiniz. `live.lean-lang.org` sayfası Lean ve Mathlib'i bir sunucuda çalıştırır ve editörü ile infoview'u web tarayıcısında gösterir. Yukarıdaki iki satırı oraya yazın, imleci son satıra koyun ve `4` görürsünüz.

Web editörü ilk deneme için, bu bölümün kısa listeleri için ve başkalarına soru sormak için iyidir (@sec:ide-help). Sınırları vardır. Lean ve Mathlib sürümünü sunucu seçer ve sürüm değişir. Dosyalarınız tarayıcıda kalır ve çok dosyalı bir proje oluşturamazsınız. Uzun bir dosya yavaştır. Başlamak için kullanın, Bölüm 2 için kendi bilgisayarınıza geçin.

::: check chk:ide-install
1. Şu komutların her biri, @fig:ide-toolchain içindeki dört katmandan hangilerini kullanır: `elan`, `lake build`, `lean --version`?
2. Projenizin `Basic.lean` dosyasını tek başına açtınız ve `import Mathlib` satırının altı kırmızı çizili. Ne yaparsınız?
3. Web editörünün yapamadığı ama bilgisayarınıza kurulumun yapabildiği iki şeyi söyleyin.
:::
