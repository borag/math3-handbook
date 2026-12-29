---
title: "Notlar"
source: content/N15-several-complex-variables/11-bergman-kernel/notes.md
source_hash: "5df0e006"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Stefan Bergman doktora tezine 1920'de Berlin'de, Richard von Mises'in yanında başladı. Tez, harmonik fonksiyonların ortogonal fonksiyonlar cinsinden açılımı üzerineydi ve 1922'de yayımlandı [@bergman1922; @sauer2026]. 1932'de, üniversite öğretim üyeliği sınavında, iki karmaşık değişken için ortogonal fonksiyonlar üzerine konuştu. 1933'te, Nasyonal Sosyalist hükûmetin yeni yasasıyla işini kaybetti [@sauer2026].

Bölümün ikinci yarısı için Range'in bir raporunu izliyoruz [@range2010]. Teğetsel denklemler Wirtinger'in 1926 tarihli bir makalesinde zaten vardır. Severi 1931'de gerçek analitik fonksiyonlar için bir genişletme teoremi ispatladı. Hellmuth Kneser 1936'da bir yana genişletmeyi, $\mathbb{C}^2$'de güçlü sözde dışbükey bir noktanın yakınındaki sürekli fonksiyonlar için buldu. Lewy bu teoremi yirmi yıl sonra yeniden ispatladı [@lewy1956] ve Kneser'in makalesini bilmiyordu. Bundan bir yıl sonra çözümü olmayan denklemi yayımladı [@lewy1957].

Kısım 11.7'deki teorem, Hartogs teoremi üzerine makalesi nedeniyle [@bochner1943], sık sık Bochner'in adını taşır. Range'e göre bu ad bir hatadır. Fichera teoremi 1957'de gerçek analitik veriler olmadan ispatladı. Kohn ve Rossi, karmaşık bir manifolddaki bir bölgenin sınırı üzerindeki formları inceledi. Levi formu üzerinde bir koşul altında, pürüzsüz CR fonksiyonlarını sınırdan bölgeye genişlettiler [@kohnrossi1965].

Fefferman'ın çekirdeğin sınırdaki davranışı üzerine teoremi 1974'tendir [@fefferman1974]. Bell ve Ligocka'nın dönüşümler için sonraki ispatı yalnızca Bergman izdüşümünün düzenliliğini kullanır [@bellligocka1980].

## Buradan nereye

Bölüm 12 ağırlıklı çekirdeği kullanır, @prop:berg-weight. Üst sınır veren bir genişletme teoremi, $K_\varphi(z, z)$ için alttan kestirimler verir ve böyle kestirimler çoklu alt harmonik bir fonksiyonun kutuplarını betimler.

Sınırlı bir bölgenin, ayrık bir otomorfizmalar grubuyla kompakt bir bölüm uzayı varsa bölgenin ne kadar simetrisi olmak zorundadır? 24 Eylül 2026 tarihli bir ön baskı, böyle bir bölgenin, polinom eşitsizlikleriyle verilmişse, sınırlı ve simetrik bir bölgeye biholomorf olduğunu iddia ediyor [@openai2026semialgebraic]. 25 Eylül 2026 tarihli bir ön baskı, tam bir Kähler metriği olan, üç boyutlu, büzülebilir bir bölge üzerinedir. Metriğin bütün gerçek kesit eğrilikleri iki negatif sabitin arasındadır. Ön baskı, bu bölgenin sınırlı bir bölgeye biholomorf olmadığını iddia ediyor [@openai2026pinched]. İki ön baskı da hakem denetiminden geçmemiştir.

## Bağlantı: kısmi diferansiyel denklemler

N9 Cauchy-Kovalevskaya teoremini, @thm:pcl-kovalevskaya, ispatlar: gerçek analitik verilerle doğrusal bir denklemin yerel çözümleri vardır. @thm:berg-lewy “gerçek analitik” yerine “pürüzsüz” konulamayacağını gösterir. Sabit katsayılı operatörler için böyle bir engel yoktur [@malgrange1956].

## Bağlantı: Riemann geometrisi

Bergman metriğinin gerçek kısmı G8 anlamında bir Riemann metriğidir ve bölgenin otomorfizmaları izometrilerdir. Yuvar üzerinde bu, karmaşık hiperbolik metriktir. Diferansiyel geometrinin ikinci bir değişmez metriği vardır: tam Kähler-Einstein metriği. İkisi yuvar üzerinde aynıdır. $\mathbb{C}^2$'de sonlu tipli, pürüzsüz, sınırlı ve sözde dışbükey bir bölge üzerinde, ikisi yalnızca bölge yuvara biholomorfsa bir çarpan farkıyla aynıdır [@savalexiao2023].

## Başka kitaplar

Krantz [@krantz2001] Bergman çekirdeğini, değişmez metrikleri ve Lewy denklemini ele alır. Range [@range1986] teoriyi integral formülleriyle kurar ve biholomorf dönüşümlerin sınırdaki davranışına uygular. CR fonksiyonlarının $\bar\partial$-denklemiyle genişletilmesi Hörmander'in kitabında da vardır [@hormander1990] ve 1965 tarihli makalesinde çekirdek için sınırda kestirimler vardır [@hormander1965]. Boas ve Straube, Bergman izdüşümünün sınırdaki düzenliliği üzerine bir derleme makalesi yazdı [@boasstraube1996]. Merker ve Porten'in derleme makalesi, her koboyuttan altmanifoldlar üzerindeki CR fonksiyonlarını konu alır [@merkerporten2006].

## Lean

Mathlib'de yeniden üreten çekirdekli Hilbert fonksiyon uzayları, `RKHS`, `RKHS.kernel` çekirdeği ve `RKHS.kerFun_inner` yeniden üretme formülü vardır [@mathlib2026]. Kapalı bir alt uzay üzerine ortogonal izdüşüm `Submodule.starProjection`'dır. $A^2(\Omega)$ uzayını, dönüşüm kuralını, CR fonksiyonlarını ya da Lewy denklemini orada bulamadık.
