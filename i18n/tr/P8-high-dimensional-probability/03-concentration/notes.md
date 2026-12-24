---
title: Notlar
source: content/P8-high-dimensional-probability/03-concentration/notes.md
source_hash: "6ced1919"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Paul Lévy, küre üzerindeki izoperimetrik teoremin bir sonucunu gördü. Yüksek boyutta $1$-Lipschitz bir fonksiyon, küçük ölçülü bir küme dışında neredeyse sabittir [@levy1951]. Erhard Schmidt, küre üzerindeki izoperimetrik teoremi her boyutta ispatladı [@schmidt1948].

Aryeh Dvoretzky, yüksek boyutlu her dışbükey cismin bir elipsoide yakın kesitleri olduğunu ispatladı [@dvoretzky1961b]. Vitali Milman 1971'de yeni bir ispat verdi [@milman1971]. Rastgele bir kesit aldı ve normun bu kesit üzerinde hemen hemen sabit olduğunu göstermek için Lévy'nin gözlemini kullandı.

Christer Borell ve ondan bağımsız olarak Vladimir Sudakov ile Boris Tsirelson, Gauss uzayındaki izoperimetrik eşitsizliği ispatladı [@borell1975; @sudakovtsirelson1974]. @thm:cms-gauss için iki bağımsız kopyanın döndürülmesiyle verilen ispat Bernard Maurey ve Gilles Pisier'ye aittir. Bu ispat Pisier'nin ders notlarındadır [@pisier1986]. İzoperimetrik teoremin @exr:cms-two-point içindeki ispatı Yoav Benyamini'yi izler [@benyamini1984].

William Johnson ve Joram Lindenstrauss, Lipschitz fonksiyonların genişletilmesi üzerine bir problem için @cor:cms-few-dimensions sonucuna ihtiyaç duydu [@johnson1984]. Onların dönüşümü bir rastgele izdüşümdür ve ispatları küre üzerindeki yoğunlaşmayı kullanır.

## Buradan nereye

Bölüm 4, küp üzerindeki dışbükey fonksiyonları Öklid uzaklığıyla ele alır. Bölüm 5, Gauss eşitsizliğini en iyi üs olan $\frac{t^2}{2L^2}$ ile ispatlar.

## Başka kitaplar

Michel Ledoux'nun kitabı pozitif eğrilikli uzayları ve çarpımları da ele alır [@ledoux2001, Bölüm 1 ve 2]. Roman Vershynin'in kitabı önce küreyi, sonra Gauss uzayını, her ikisini de izoperimetri yoluyla ele alır [@vershynin2018, Bölüm 5].

## Lean

Mathlib'de Fernique teoremi `ProbabilityTheory.IsGaussian.exists_integrable_exp_sq` adıyla vardır [@mathlib2026]. Teorem, $e^{a\lvert g \rvert^2}$ fonksiyonunun bir $a > 0$ için integrallenebilir olduğunu söyler, ama verdiği sınır dağılıma bağlıdır. Orada Lipschitz fonksiyonlar için bir yoğunlaşma eşitsizliği bulamadık, izoperimetrik bir teorem de bulamadık. @prop:cms-equivalence ve @lem:cms-median-mean için ispatları `Math3/P8/Ch03Concentration.lean` dosyasında vermeyi planlıyoruz. @exr:cms-lean-direction, @thm:cms-sphere ispatının yönlerle ilgili adımını ispatlar.
