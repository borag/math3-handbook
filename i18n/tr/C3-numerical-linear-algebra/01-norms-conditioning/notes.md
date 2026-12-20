---
title: Notlar
source: content/C3-numerical-linear-algebra/01-norms-conditioning/notes.md
source_hash: "32ee8865"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

J. von Neumann ve H. Goldstine, ilk elektronik bilgisayarlar için matris tersinin alınmasındaki yuvarlama hatalarını inceledi [@vonneumanngoldstine1947]. Onların sınırlarında en büyük tekil değerin en küçük tekil değere oranı olan $\kappa_2(A)$ yer alır, ama bu orana bir ad vermediler. A. Turing, bir yıl sonra, yok etmenin yuvarlama hatalarına dair bir makalede “koşul sayısı” adını verdi [@turing1948]. Bu türden iki sayı tanımladı: biri Frobenius normuyla, öteki en büyük elemanla (@exr:cond-turing).

Sayısal çalışmalar için norm teorisi Almanya'da F. Bauer çevresinde gelişti. F. Bauer, J. Stoer ve C. Witzgall mutlak ve monoton normları inceledi ve @prop:cond-absolute-monotone önermesini ispatladı [@bauerstoerwitzgall1961]. Bauer'in en iyi ölçeklenmiş matrisler üzerine makalesi [@bauer1963] @thm:cond-bauer-scaling teoremini içerir. N. Gastinel tekilliğe uzaklığı tezinde buldu, W. Kahan ise teoremi her operatör normu için kısa bir ispatla verdi [@kahan1966]. R. Skeel, ölçeklemenin ve yinelemeli iyileştirmenin neden işe yaradığını açıklamak için bileşen bazında koşul sayılarını ortaya koydu [@skeel1979].

Yalnızca tekil değerlere bağlı normlar, onları 1937'de simetrik ölçü fonksiyonlarıyla tanımlayan von Neumann'a dayanır. Ky Fan, normlarının arkasındaki maksimum ilkelerini ispatladı [@fan1951], R. Schatten ise 1950'den itibaren kendi adını taşıyan normları inceledi. Vandermonde matrislerinin koşul sayılarının büyümesini W. Gautschi buldu [@gautschi1974], gerçek düğümler için üstel alt sınırı B. Beckermann ispatladı [@beckermann2000]. N. Higham'ın kitabı [@higham2002] bu teoriyi tarihçesiyle birlikte toplar.

## Buradan nereye

Bölüm 2, bu bölümdeki koşul sayılarını geri hatalara bağlar: Rigal ile Gaches'in norm bazında geri hatası ve Oettli ile Prager'in bileşen bazında geri hatası, $\kappa(A)$ ve $\operatorname{cond}(A, x)$ sayılarının eşleridir. Bölüm 3, bir LU ayrışımından $\kappa_1(A)$ değerini $O(n^2)$ işlemle kestirir. Bölüm 4, en küçük karelerin $\kappa_2(A)^2$ koşul sayısına sahip olabileceğini gösterir, Bölüm 5 ise @thm:cond-gastinel-kahan teoremini sayısal ranka dönüştürür.

Bölüm 6, özdeğerlerin koşulunu, özvektörlerden oluşan bir $V$ matrisi için $\kappa(V)$ ile ölçer. Bölüm 12, eşlenik gradyanların hatasını $\sqrt{\kappa_2(A)}$ ile sınırlar, Bölüm 13 ise ön koşullandırmayla $\kappa$ değerini küçültür. Orada köşegen ölçekleme @sec:cond-componentwise konusunu sürdürür. N6'da integraller için Hölder eşitsizliği, $L^p$ uzaylarını ve onların duallerini verir.

## Başka kitaplar

N. Higham [@higham2002, Bölüm 6 ve 7] normları ve doğrusal sistemlerin pertürbasyonunu ele alır; bileşen bazındaki teoriyi eksiksiz işler. G. Golub ve C. Van Loan [@golubvanloan2013, Bölüm 2] matris normlarını ve kare sistemlerin duyarlılığını kısa biçimde verir. R. Horn ve C. Johnson [@hornjohnson2013, Bölüm 5] vektör ve matris normlarına ilişkin olguları, dual normlar ve üniter değişmez normlarla birlikte ispatlar. L. Trefethen ve D. Bau [@trefethenbau1997, Ders 3 ve 12] normları ve koşul sayılarını bu cildin diliyle verir.
