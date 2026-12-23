---
title: "Notlar"
source: content/N11-elliptic-equations/07-lp-estimates/notes.md
source_hash: "8f429f43"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Calderón ve Zygmund eşitsizliği 1952'de ispatladılar [@calderonzygmund1952]. Bir değişkenli fonksiyonlar için böyle sonuçlar 1920'lerden beri biliniyordu. Bunların ispatları holomorf fonksiyonları kullanıyordu ve bunlar daha yüksek boyutlarda yoktur. Onların yerini durma küplerindeki ayırma aldı. Makale, büyüklüğü $|x|^{-n}$ olan ve küreler üzerindeki ortalaması $0$ olan genel çekirdekleri ele alır. Bir potansiyelin ikinci türevleri onun ilk uygulamasıdır.

Agmon, Douglis ve Nirenberg, sınıra kadar olan kestirimleri 1959'da, her çift mertebeden denklemler ve genel sınır koşulları için ispatladılar [@agmon1959]. @sec:ecz-variable kısmındaki dondurma, Schauder teorisindekiyle aynı çizgiyi izler.

John ve Nirenberg @lem:ecz-exponential lemmasını 1961'de ispatladılar [@johnnirenberg1961]. Sonraki yıllar, onların fonksiyonlarının birçok problemde sınırlı fonksiyonların doğru karşılığı olduğunu gösterdi.

Meyers teoremini 1963'te buldu [@meyers1963]. Onun ispatı bizimkinden farklıdır (@exr:ecz-meyers-limit). Gehring lemmasını on yıl sonra, kuazikonform dönüşümler üzerine bir makalede ispatladı [@gehring1973]. Başkaları, lemmanın Caccioppoli eşitsizliğiyle birleştirildiğinde, hiçbir çekirdek olmadan Meyers teoremini verdiğini gördüler. Bu ispat sistemler ve doğrusal olmayan denklemler için de işler, dolayısıyla bugün alışılmış olan odur. Astala düzlemdeki en iyi üssü 1994'te buldu [@astala1994].

## Buradan nereye

Bölüm 8, @thm:ecz-solvability teoremini özfonksiyonların ve $-\Delta u = f(u)$'nun çözümlerinin düzenliliği için kullanır. Bölüm 9'un katsayıları @sec:ecz-meyers kısmındakilerle aynıdır ve pozitif kuvvetlerden negatif kuvvetlere geçiş adımı için @lem:ecz-exponential lemmasını alır. Bölüm 10 güçlü çözümlere döner: maksimum ilkesi yalnızca $u \in W^{2,n}$ gerektirir ve o zaman @cor:ecz-uniqueness genel katsayılar için geçerlidir. Bölüm 12, @lem:ecz-gehring lemmasını sistemler için kullanır.

## Başka kitaplar

[@gilbargtrudinger2001, Bölüm 9] güçlü çözümler için standart kaynaktır ve @sec:ecz-variable kısmının kestirimlerini kesin varsayımlarla içerir. [@stein1970, Bölüm I ve II] operatörleri kendileri için geliştirir. [@giaquinta1983, Bölüm V] ters Hölder eşitsizliklerine ve sistemlere ayrılmıştır. [@hanlin2011, Bölüm 3] John ve Nirenberg'in lemmasını birkaç sayfada ispatlar.

Mathlib'de katmanlı pasta formülü ve Vitali'nin örtü lemması vardır [@mathlib2026]. Yazım sırasında orada bir Calderón-Zygmund eşitsizliği bulmadık. Durma küpleri iyi bir ilk hedeftir, çünkü ispat dyadik küpler üzerinde bir özyinelemedir. @exr:ecz-lean-cubes çözümü, merkezdeki kestirimi basamak fonksiyonları için ispatlar.
