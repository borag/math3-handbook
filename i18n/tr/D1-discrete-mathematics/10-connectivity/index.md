---
title: Yürüyüşler, yollar ve bağlantılılık
source: content/D1-discrete-mathematics/10-connectivity/index.md
source_hash: "16503226"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir labirent bir çizgedir. Köşeler, bir koridorun ayrıldığı ya da bittiği yerlerdir; ayrıtlar ise aralarındaki koridorlardır. Labirentten çıkmak için bulunduğunuz yerden çıkışa giden bir yola ihtiyacınız vardır. Bu yolların en kısası, kaç koridordan geçmeniz gerektiğini söyler. Bir bilgisayar bu yolu, başlangıçtan her seferinde bir adım, sudaki bir dalga gibi katman katman yayılan bir aramayla bulur.

Bu bölüm bir çizgenin nasıl bir arada durduğunu inceler. Önce yürüyüşlerle başlar: bir gezginin geçtiği köşe listeleriyle ve onların özel türleriyle, yani patikalar, yollar ve döngülerle. Bir çizgede her köşeden diğer her köşeye gidebiliyorsanız çizge bağlantılıdır. Her çizge bağlantılı parçalara, yani bileşenlerine ayrılır. Bu parçaları iki arama bulur: en kısa yolları da bulan genişlik öncelikli arama ve kaybı çizgeyi kesen ayrıtları da bulan derinlik öncelikli arama. @fig:walk-trail-path içindeki resim, küçük bir çizgede bir yürüyüşü, bir patikayı ve bir yolu gösterir.

::: figure fig:walk-trail-path {fig=d1-walk-trail-path width=0.95}
Aynı çizgede bir yürüyüş, bir patika ve bir yol. Renkli ayrıtların üzerindeki sayılar, onları kullanan adımlardır. $(1, 2, 5, 2, 3)$ yürüyüşü $25$ ayrıtından iki kez geçer. $(6, 1, 2, 3, 4, 5, 2)$ patikası hiçbir ayrıtı iki kez kullanmaz ama 2 köşesinden iki kez geçer. $(6, 5, 4, 3)$ yolu hiçbir şeyi tekrarlamaz.
:::

Sonra bölüm Königsberg köprülerine döner. Euler teoremi, bağlantılı bir çizgenin her ayrıtı bir kez kullanan bir yürüyüşe hangi durumlarda sahip olduğunu tam olarak söyler. Hierholzer algoritması da böyle bir yürüyüşü bulur. Ayrıtlar yerine köşeler için sorulan soru, yani her köşeden bir kez geçen bir döngü, benzer görünür ama çok daha zordur: bilinen hızlı bir sınama yoktur ve Dirac teoremi yalnızca yeterli bir koşul verir. Bölüm, iki parçalı çizgeler için bir sınamayla biter: bir çizge ancak ve ancak uzunluğu tek sayı olan bir döngüsü yoksa iki parçalıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- yürüyüşleri, patikaları, yolları ve döngüleri birbirinden ayırmak ve bir yürüyüşü bir yola kısaltmak;
- erişilebilirliğin bir denklik bağıntısı olduğunu ispatlamak ve bir çizgenin bağlantılı bileşenlerini bulmak;
- genişlik öncelikli aramayı elle ve programla çalıştırmak ve uzaklıkları bulduğunu ispatlamak;
- derinlik öncelikli aramayı çalıştırmak ve bir çizgenin köprülerini bulmak;
- Euler teoremiyle bir çizgenin Euler patikasına ya da Euler devresine sahip olup olmadığına karar vermek ve Hierholzer algoritmasıyla bir tane bulmak;
- Dirac teoremini ispatlamak ve basit durumlarda bir çizgenin Hamilton döngüsü olmadığını göstermek;
- bir çizgenin ancak ve ancak uzunluğu tek sayı olan döngüsü yoksa iki parçalı olduğunu ispatlamak ve bir program yardımıyla iki renkle bir boyama ya da uzunluğu tek sayı olan bir döngü bulmak.

## Ön koşullar

Bölüm 9'u bilmeniz gerekir: çizgeler, dereceler ve el sıkışma lemması (@thm:handshake), alt çizgeler, iki parçalı çizgeler (@def:bipartite-graph) ve @alg:graph-type içindeki çizge tipi. F1'den [[equivalence-relation|denklik bağıntıları]] ve onların [[equivalence-class|sınıfları]] (F1 Bölüm 6), [[proof-by-contradiction|çelişkiyle ispat]] ve [[strong-induction|güçlü tümevarım]] (F1 Bölüm 7) gerekir.
