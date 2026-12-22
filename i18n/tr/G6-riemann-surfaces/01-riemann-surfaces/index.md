---
title: "Riemann yüzeyleri ve holomorf dönüşümler"
source: content/G6-riemann-surfaces/01-riemann-surfaces/index.md
source_hash: "d2df13bb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\sqrt{z}$ fonksiyonunun her $z \neq 0$ noktasında iki değeri, $\log z$ fonksiyonunun ise sonsuz sayıda değeri vardır. Riemann'ın cevabı, fonksiyonu düzlemin üzerinde duran ve her değer için yalnız bir noktası olan bir yüzeye yaymaktı. Bu yüzeyde fonksiyonun her noktada yalnız bir değeri vardır. @fig:rsurf-opening içindeki resim $\sqrt{z}$'nin yüzeyini gösteriyor: pozitif gerçek eksen boyunca kesilmiş ve çapraz yapıştırılmış iki düzlem kopyası. Bu bölüm böyle yüzeyleri kendi başlarına uzaylar, yani Riemann yüzeyleri yapar ve bunlar arasındaki holomorf dönüşümleri inceler.

::: figure fig:rsurf-opening {fig=g6-rsurf-opening width=0.7}
$|z| < 1$ diskinin üzerinde $\sqrt{z}$'nin yüzeyi. İki yaprak $[0, 1)$ doğru parçası boyunca kesilmiştir. Her yaprakta kesimin üst kenarı, öteki yapraktaki alt kenara yapıştırılır; bu yüzden $0$'ın çevresinde bir kez dönen bir ilmek bir yapraktan ötekine geçer. Bir noktanın yüksekliği $\operatorname{Im} \sqrt{z}$'dir ve bunun işaretleri iki yaprakta zıttır. Kesimin üzerinde yükseklik $0$'dır ve uzaydaki çizim orada yaprakların birbirini kesmesine izin vermek zorundadır.
:::

Kısım 1.1, $\sqrt{z}$ ve $\log z$'nin yüzeylerini N5'teki analitik devamdan kurar. Kısım 1.2, Riemann yüzeyini geçiş dönüşümleri holomorf olan haritalarla tanımlar; Kısım 1.3 ise ilk örnekleri verir: $\mathbb{C}$'nin açık kümeleri, $\mathbb{P}^1$ Riemann küresi ve $\mathbb{C}/\Lambda$ simitleri. Kısım 1.4 ve 1.5, N5'in holomorf fonksiyonlar ve dönüşümler teorisini, özdeşlik teoreminden $z \mapsto z^k$ yerel biçimine kadar, yüzeylere taşır. Kısım 1.6 ve 1.7, afin ve projektif düzlem eğrilerinden Riemann yüzeyleri kurar. Kısım 1.8 kompakt bir Riemann yüzeyinin cinsini tanımlar ve Kısım 1.9, G3'ün yüzeyleriyle buluşur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- karmaşık haritalardan oluşan bir atlastan bir Riemann yüzeyi kurmak ve haritaları verilmiş bir uzayın Riemann yüzeyi olduğunu kontrol etmek;
- bir Riemann yüzeyinin yönlendirilebilir pürüzsüz bir yüzey olduğunu ve kompakt bir Riemann yüzeyi üzerindeki holomorf bir fonksiyonun sabit olduğunu ispatlamak;
- meromorf bir fonksiyonun, $\infty$ dahil, $\mathbb{P}^1$'in her noktasındaki mertebesini hesaplamak ve holomorf bir dönüşümün $z \mapsto z^k$ yerel biçimini kullanmak;
- $\mathbb{C}$'nin ve $\mathbb{P}^1$'in otomorfizmalarını bulmak;
- bir düzlem eğrisinin pürüzsüz olduğunu göstermek, haritalarını yazmak ve $x$-düzlemindeki bir yol boyunca $y$'nin değerlerini elle ve Go paketi `continuation` ile izlemek;
- $\mathbb{P}^1$'in ve bir simidin cinsini yüzeylerin sınıflandırılmasından bulmak.

## Ön koşullar

N5'ten Riemann küresine (@def:hol-riemann-sphere), özdeşlik teoremine ve maksimum modül ilkesine (@thm:cif-identity, @thm:cif-maximum-modulus) ihtiyacınız var. Kutuplara, mertebelerine ve sonsuzdaki noktaya (@def:laur-order, @def:laur-meromorphic, @def:laur-infinity, @thm:laur-rational) ihtiyacınız var. Holomorf bir fonksiyonun yerel biçimine (@thm:argp-local-form, @thm:argp-open-mapping) ve Möbius dönüşümlerine (@thm:conf-mobius-group) de ihtiyacınız var. Son olarak analitik devam (@def:gz-function-element, @thm:gz-monodromy) ve $\mathbb{C}/\Lambda$ simitleri (@def:ell-torus) gelir. G4'ten atlaslara ve maksimal atlaslara (@def:smf-atlas, @thm:smf-maximal-atlas), yönlendirmelere (@def:stk-orientation) ve üçgenleme teoremine (@thm:pou-triangulation) ihtiyacınız var. G5'ten örtü dönüşümlerine (@def:covr-covering), yüzeylerin sınıflandırılmasına (@thm:cw-classification) ve kapalı bir manifoldun en üst homolojisine (@thm:pdual-top-homology) ihtiyacınız var. N2'den kapalı fonksiyon teoremine (@thm:implicit-function) ihtiyacınız var.
