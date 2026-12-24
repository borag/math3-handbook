---
title: "Neler hâlâ ters gidebilir"
source: content/F7-type-theory/12-lean-kernel/07-lkern-trust.md
source_hash: "1f3f0a5c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

de Bruijn ölçütü güveni bütün Lean'den çekirdeğe ve üç aksiyoma taşır ama güveni ortadan kaldırmaz.

## Çekirdekteki hatalar

Lean 4'ün çekirdeğinde Temmuz 2026'da bulunan iki hata, çekirdek hatasının neye benzediğini gösterir. İkisi de bildirildikten sonra bir gün içinde düzeltildi ve Lean 4.36.0 her iki düzeltmeyi de içerir.

Lean 4 deposunun 14484 numaralı sorununda Hulin, çekirdeğin bir `opaque` bildiriminin değerini, tanımlarda ve teoremlerde yaptığı gibi serbest değişkenler açısından denetlemediğini gösterdi. Bir metaprogram önce çekirdeğe, bir serbest değişkenin tipini önbelleğine kaydettirebiliyor, sonra değeri o serbest değişken olan, tipi `False` olan opak bir sabit ekleyebiliyordu. Düzeltme olan 14498 numaralı çekme isteği, çekirdeğin opak değerleri de denetlemesini sağlar. Düzeltme, dışa aktarma biçimi serbest bir değişkeni ifade edemediği için @sec:lkern-print-axioms içindeki bağımsız denetleyicilerin bu hatadan etkilenmediğini de not eder.

14576 numaralı sorunda, Collatz sanısının Lean'deki iddia edilen bir ispatı denetlenirken aksiyomsuz bir `False` ispatı bulundu. Çekirdek, parametreleri yanlış tipli iç içe bir tümevarımsal tip kabul edildikten sonra, yapısı, izdüşümü alınan değerle uyuşmayan bir izdüşümü kabul etti. Düzeltme olan 14577 numaralı çekme isteği, çekirdeğin her iç içe geçen kullanımın parametrelerini denetlemesini sağlar. İç içe tiplerin çevirisi (@def:indt-declaration) bu parametreleri atlamıştı. Carneiro, `lean4lean` programını yazarken bulduğu üçüncü bir hatayı bildirir [@carneiro2024].

## Çekirdeğin çevresinden geçen yollar

`implemented_by` özniteliği, derleyiciye bir fonksiyonun yerine başka bir fonksiyonu çalıştırmasını söyler. Çekirdek tanımı görür, derlenmiş kod ise çekirdeğin hiç karşılaştırmadığı öbür fonksiyonu çalıştırır. Bu durum bir ispat için yalnızca ispat derlenmiş kod çalıştırdığında önemlidir; `native_decide` böyle yapar.

::: proposition prop:lkern-native-decide (`native_decide` bir aksiyom ekler) {lean="none: the statement is about the axioms that a tactic adds, which a statement in Lean cannot express"}
Lean 4.36.0'da `c`, ifadesi $p$ olan, $p$ için bir `Decidable` örneği bulunan ve `native_decide` ile ispatlanan bir teorem olsun. Taktik `decide p` ifadesini derler, çalıştırır ve sonuç `true` ise `c._native.native_decide.ax_1_1 : decide p = true` aksiyomunu ekler, sonra $p$'yi bu aksiyoma uygulanan `of_decide_eq_true` ile ispatlar. Bu yüzden `#print axioms c` bu aksiyomu listeler.
:::

::: proof
Bunu Lean 4.36.0'da denetledik. `theorem nd : (12345 : Nat) * 6789 = 83810205 := by native_decide` için `#print axioms nd` çıktısı `[nd._native.native_decide.ax_1_1]` olur, aksiyomun tipi `decide (12345 * 6789 = 83810205) = true` olur ve `nd` değeri, aksiyoma uygulanan `of_decide_eq_true` olur.
:::

`implemented_by` ile aksiyom yanlış olabilir ve Lean 4.36.0 bu durumda bir `False` ispatını kabul eder (@exr:lkern-native-decide). `#print axioms` çıktısı yeni aksiyomu gösterir ve math3-lean içindeki `checkaxioms` onu reddeder (@prop:m3l-axioms-check). Başvuru kılavuzu, bu aksiyomların yalnızca çekirdeğe değil bütün derleyiciye bağlı olan ispatları izlediğini söyler [@leanreference2026].

`sorryAx : (α : Sort u) → Bool → α` aksiyomu her tipten bir eleman verir. Ayrıntılandırıcı onu, bir ispatın eksik olduğu yere, `sorry` kelimesinden ya da bir hatadan sonra koyar. Lean bildirimin `sorry` kullandığı konusunda uyarır ve `#print axioms` komutu `sorryAx` aksiyomunu listeler. Her şeyi ispatlayan bir aksiyomdur ve bitmiş bir ispat onu kullanmamalıdır.

Bazı yollar hiçbir aksiyom bırakmaz: @sec:lkern-role içindeki `debug.skipKernelTC` seçeneği, bir bildirimi denetlemeden ekleyen `addDeclWithoutChecking` fonksiyonu ve bellekteki ortamı değiştiren bir metaprogram. `leanchecker` ve @sec:lkern-print-axioms içindeki dış denetleyicilerin nedeni bunlardır. Bu araçlar sonucu yeni bir süreçte ya da dışa aktarmadan yeniden denetler.

## Derleyici ve makine

Lean'in çekirdeği, bir C++ derleyicisiyle derlenmiş C++ kodudur ve @prop:lkern-nat-literals içindeki aritmetik GMP kütüphanesiyle yapılır. Derleyicide, GMP'de ya da donanımda bir hata, çekirdeğin yanlış bir terimi kabul etmesine yol açabilir. Bağımsız denetleyiciler, koda duyulan güveni azalttıkları gibi buna duyulan güveni de azaltır: `nanoda` ve `con-ron` Rust ile yazılmıştır, yani farklı bir derleyiciden geçerler. `con-leche` ve `lean4lean` Lean ile yazılmıştır ve Lean'in derleyicisini paylaşır. @fig:lkern-trust katmanları gösterir.

::: figure fig:lkern-trust {fig=f7-lkern-trust width=1.0}
Lean ile denetlenen bir ispatta güven katmanları; altta donanım, üstte ifade vardır. Boyalı gösterilen çekirdek ve üç aksiyom, de Bruijn ölçütünün bizden güvenmemizi istediği parçadır; bunların altında C++ derleyicisi, GMP, işletim sistemi ve donanım vardır. Bağımsız denetleyiciler, kendi derleyicileriyle çekirdeğin yanında ikinci bir sütun oluşturur. İki sütun da bir üstteki katman olan Lean'in tip teorisini gerçekler.
:::

## Tip teorisi

Son olarak kurallar yanlış olabilir: hatasız bir çekirdek de, tip teorisi `False` ifadesini ispatlıyorsa, onun bir ispatını kabul edebilir. Carneiro, Lean 3'ün tip teorisini eksiksiz biçimde ortaya koydu ve şunu ispatladı [@carneiro2019].

::: theorem thm:lkern-carneiro (Lean'in tip teorisi, Carneiro'ya göre) {lean="none: the statement needs the set model of Lean and the undecidability of its definitional equality, which are long"}
Lean 3'ün üç aksiyomlu tip teorisi için:

1. $n$ tane erişilemez kardinalli ZFC, her $n$ için tutarlıysa Lean tutarlıdır (Sonuç 6.8);
2. bir terimin tanımsal eşitlik farkıyla tek bir tipi vardır (Teorem 4.1);
3. tanımsal eşitlik ve dolayısıyla tip denetimi karar verilemezdir;
4. çekirdeğin yaptığı denetim, tanımsal eşitliği gerektiren karar verilebilir bir testtir, ama karar verdiği bağıntı geçişken değildir ve bu bağıntı için indirgeme tipleri korumaz.
:::

Madde 1, her evrenin erişilemez bir $\kappa$ kardinali için bir $V_\kappa$ kümesi olduğu bir küme modeliyle, yani @thm:lkern-quot-sound içindeki modelle ispatlanır (@sec:univ-sizes).

Teorem Lean 3 hakkındadır. Lean 4, çekirdeğe yapılar için η, aritmetiğiyle birlikte literaller ve iç içe tümevarımsal tipler ekledi. Lean 4 için `lean4lean`, çekirdeğin doğruluğunun bazı kısımlarını Lean içinde ispatlar [@carneiro2024] ve `con-leche`, kabul ettiği hiçbir ortamın `False` ifadesini ispatlamadığını söyleyen bir teorem ortaya koyar (@sec:lkern-print-axioms).

::: check chk:lkern-trust
1. `#print axioms` neden `native_decide` ile yapılan bir ispatı gösterir de `debug.skipKernelTC` ile eklenen bir ispatı göstermez?
2. @thm:lkern-carneiro içindeki hangi madde, çekirdeğin iyi tipli bir terimi reddedebileceğini söyler?
:::
