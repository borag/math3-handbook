---
title: Notlar
source: content/F13-proof-theory/07-dialectica/notes.md
source_hash: "025cf8dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

K. Gödel ve G. Gentzen negatif çeviriyi 1933'te, birbirinden habersiz olarak buldu. Gentzen, Gödel'inkini duyunca makalesini geri çekti. A. Kolmogorov'un daha 1925'te benzer bir çevirisi vardı, ama onu bilen azdı. A. Heyting'in sezgici mantık ve aritmetik için aksiyomları 1930'dandır.

S. C. Kleene gerçeklenebilirliği 1945'te yayımladı [@kleene1945]. Sezgici bir varlık iddiasının, bir tanığın tamamladığı eksik bir bildirim olduğunu kesinleştirmek istiyordu. $\mathsf{HA}$'nın bütün teoremlerinin gerçeklendiği teoremi, öğrencisi D. Nelson'a aittir. Kleene'nin aynı makalesinde, bazı maddelerde ispat isteyen ve @exr:dial-disjunction-property alıştırmasındakine yakın bir varyant vardır. Bugün yaygın olan doğruluklu biçimi ilk kez R. J. Grayson verdi. Bu, Kleene ve Troelstra'nın q-gerçeklenebilirliğinin bir varyantıdır.

Gödel, yorumunu yayımlamadan çok önce bulmuştu. 1941'de Yale'de bir konuşmada ondan söz etti; makale ise 1958'de, *Dialectica*'nın P. Bernays'ın 70. doğum günü için çıkan bir sayısında yayımlandı [@godel1958]. S. Feferman, yorumun Gödel'in çalışmalarındaki yeri üzerine yazdı [@feferman1998]. G. Kreisel 1950'lerde, bir teoremin yalnızca doğru olduğunu bilmekle kalmayıp onu sınırlı araçlarla ispatlamışsak daha fazla ne bildiğimizi sordu. Karşı örneksizlik yorumu 1951'dendir [@kreisel1951]. Değiştirilmiş gerçeklenebilirliğin kökeni 1959 tarihli makalesindedir [@kreisel1959]. C. Spector, Gödel'in yorumunu analize genişletti. 1961'de öldü; makale 1962'de çıktı [@spector1962]. W. W. Tait 1967'de T sisteminin terimlerinin normal biçimleri olduğunu ispatladı [@tait1967].

H. Friedman çevirisini 1978'de yayımladı [@friedman1978]. A. Dragalin aynı fikri bağımsız olarak buldu. 1990'lardan beri U. Kohlenbach ve başkaları, *ispat madenciliği* (proof mining) adı altında, yorumları analizde yeni sınırlar bulmak için kullanıyor [@kohlenbach2008].

Kleene, Kreisel, Spector, Friedman ve Gödel'in özgün makalelerini ve Troelstra'nın kitabındaki Howard'ın ekini açamadık. Kitapları [@troelstra1973; @kohlenbach2008] ve derleme makalesini [@avigadfeferman1998] de okumadık. Kaynakça bilgileri 27 Aralık 2026'da kontrol edildi. Bütün bu çalışmaların içeriği hakkında söylediklerimiz, onları kaynak gösteren daha sonraki makalelere dayanır. Gerçeklenebilirliğin tarihi için J. van Oosten'in ve J. R. Moschovakis'in derleme makalelerini kullandık. Bu bölümdeki ispatlar bütünüyle yazılmıştır ve bu çalışmalara dayanmaz. Yalnızca aktardığımız iki sonuç, @thm:dial-spector ve @rem:dial-extensionality içindeki Howard sınırı, hiçbir ispatta kullanılmaz. Birincisinin ifadesini T. Powell'ın tezinde, ikincisini Kohlenbach'ın majorantlanabilir fonksiyoneller üzerine makalelerinde kontrol ettik.

## Başka gelenekler

Birçok kitap $\mathsf{HA}^\omega$'yı $\lambda$ yerine birleştiricilerle tanımlar ve daha yüksek tipteki terimler arasındaki eşitlikleri formül olarak ekler. Böyle eşitliklere karar veren bir teoriye *içlemsel* (intensional), zayıf bir genişleme kuralı olan bir teoriye *zayıf genişlemeli* (weakly extensional) denir. Bizde yalnızca sayılar arasında eşitlikler vardır ve birbirine çevrilebilir terimleri özdeşleştiririz.

Negatif çevirinin birkaç biçimi vardır. Kuroda'nınki formülün önüne bir, her $\forall$'nin arkasına da bir çifte değilleme koyar. J. R. Shoenfield'ınki çeviriyi Gödel'in yorumuyla bir tek adımda birleştirir ve her formül için yalnızca iki niceleyici listesi kullanır.

İki itiraz birleştirilecekse ikisi de tutulabilir ve itiraz sonlu bir kümeyle sınırlanabilir. Bu, J. Diller ve W. Nahm'ın varyantıdır. $A_D$ hakkında hiçbir karar gerektirmez. Kohlenbach'ın *monoton* yorumu yalnızca tanığın bir sınırını ister ve ispat madenciliğinin başlıca aracıdır.

V. de Paiva yorumu bir kategori kurma yöntemi olarak betimledi. Mathlib'de yorum, `CategoryTheory/Dialectica/Basic.lean` dosyasında `CategoryTheory.Dial` olarak bulunur. Bu bölümün hiçbir teoreminin ispatını vermez.

## Buradan nereye

Aynı sorular başka güçteki teoriler için geri gelir. Bölüm 8'de tümevarım $\Sigma_1$ formüllerine kısıtlanır ve yorum o zaman yalnızca, ilkel özyinelemeli fonksiyonları hesaplayan $R_{\mathbb{N}}$ özyineleyicisini gerektirir. Bölüm 9, programları polinom zamanda çalışan teorilere bakar. Planlanan F22 cildi, İspat Madenciliği, yöntemi analizin ve ergodik teorinin teoremlerine uygular.

## Başka kitaplar

J. Avigad ve S. Feferman'ın derleme makalesi [@avigadfeferman1998] Dialectica yorumuna standart giriştir ve analize kadar gider. Kohlenbach'ın kitabı [@kohlenbach2008] bu bölümün bütün yorumlarını birçok uygulamayla ele alır. Bölüm 14'ü Friedman çevirisi hakkındadır. Troelstra'nın cildinde [@troelstra1973] teoriler ve modeller bütün ayrıntılarıyla bulunur. M. H. Sørensen ve P. Urzyczyn'in dersleri [@sorensen2006] konuyu, F7'deki gibi, tipli terimlere bağlar.
