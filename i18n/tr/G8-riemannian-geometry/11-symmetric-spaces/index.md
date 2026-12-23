---
title: "Simetrik uzaylar"
source: content/G8-riemannian-geometry/11-symmetric-spaces/index.md
source_hash: "0978602a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yüzeyin bir $p$ noktasını alın ve $p$'den geçen her jeodeziği ters çevirin: $\exp_p(v) \mapsto \exp_p(-v)$. Bir elipsoit üzerinde bu dönüşüm çoğu $p$ noktasının yakınında uzaklıkları değiştirir. Küre, düzlem ve hiperbolik düzlem üzerinde ise, @fig:rsym-opening içinde görüldüğü gibi, her $p$ için bir izometridir. Bir simetrik uzay, bu özelliği taşıyan bir Riemann manifoldudur. Eğrilik tensörünün işareti $R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$ biçimindedir, dolayısıyla küreler için $K > 0$'dır.

::: figure fig:rsym-opening {fig=g8-rsym-opening width=1.0}
$p$'deki simetri her bayrağı öbürüne götürür: (a) dışarıdan görülen $S^2$ küresi üzerinde, (b) düzlemde, (c) hiperbolik düzlemin disk modelinde. $p$'den geçen her mavi jeodezik, uçları yer değiştirerek kendisine gider.
:::

Koşul yalnızca uzaklıklar üzerine bir koşul gibi görünür. İçinde çok cebir vardır. Simetriler, her noktayı başka her noktaya götüren bir grup üretir ve eğrilik tensörü paralel taşıma altında değişmez. Demek ki tek bir noktadaki teğet uzay, tek bir tensörle birlikte, uzayı örtüler farkıyla belirler. Uzay, Lie gruplarının bir $G/K$ bölüm uzayıdır ve $R(X, Y)Z = -[[X, Y], Z]$ matrislerin bir parantezidir.

Kısım 11.2 ve 11.3 Riemann geometrisinde kalır. Kısım 11.4 ve 11.5 grup çiftlerine geçer ve eğriliği parantezlerle hesaplar. Kısım 11.6 basit bağlantılı bir simetrik uzayı düz bir uzaya, kompakt bir uzaya ve eğriliği $\le 0$ olan bir uzaya ayırır ve son iki türü bir dualite ile birbirine bağlar. Kısım 11.7 pozitif tanımlı matrisleri inceler. Kısım 11.8 düz alt uzayları bulur. Kısım 11.9'da iki kullanım vardır: maksimal kompakt matris grupları ve pozitif tanımlı matrislerin bir ortalaması.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen bir Riemann manifoldunun simetrik olup olmadığına karar vermek ve jeodezikleri boyunca izometrilerle hareket etmek;
- bir manifoldun ancak ve ancak $\nabla R = 0$ ise yerel simetrik olduğunu göstermek;
- involüsyonu olan bir Lie grubundan bir simetrik uzay kurmak ve eğriliğini parantezlerle hesaplamak;
- kompakt tipi ve kompakt olmayan tipi birbirinden ayırt etmek ve birinden öbürüne geçmek;
- pozitif tanımlı matrislerin uzaklıklarını, jeodeziklerini ve ortalamalarını hesaplamak;
- bir simetrik uzayın maksimal düz altmanifoldlarını ve rankını bulmak;
- $\mathrm{SL}(n, \mathbb{R})$'nin her kompakt alt grubunun $\mathrm{SO}(n)$'nin bir alt grubuna eşlenik olduğunu ispatlamak.

## Ön koşullar

Bu kitabın Bölüm 1'i: model uzaylar, $\mathbb{C}P^n$ ve iki yanlı değişmez metrikler. Bölüm 2: paralel taşıma ve Killing alanları. Bölüm 3: izometrilerin rijitliği, normal yuvarlar ve tamamen jeodezik altmanifoldlar. Bölüm 4: eğrilik tensörü, kesit eğriliği ve Ricci eğriliği ile Gauss ve Codazzi denklemleri. Bölüm 5: Jacobi alanları ve Cartan'ın yerel teoremi. Bölüm 6: tam manifoldlar ve yerel izometriler. Kısım 7.6: Bonnet ve Myers teoremi. Bölüm 8: Hadamard manifoldları ve Cartan sabit nokta teoremi. G4'ten: Lie grupları, üstel dönüşümleri ve homojen uzaylar. G5'ten: örtüler.
