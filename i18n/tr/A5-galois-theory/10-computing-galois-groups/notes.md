---
title: Notlar
source: content/A5-galois-theory/10-computing-galois-groups/notes.md
source_hash: "7f837283"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

İkinci dereceden denklemin diskriminantı, kök formülü kadar eskidir. Kübik ve dördüncü dereceden denklemlerin diskriminantları ise Cardano ve Ferrari'nin formülleriyle birlikte ortaya çıktı. Bölüm 8'in anlattığı gibi, Lagrange 1771'de dördüncü dereceden denklemin kübik rezolventini kullandı. Galois, köklerin, grup altında az sayıda değer alan bir fonksiyonunun, örneğin $\delta$ ya da $\theta_1$ gibi, grubun küçük olup olmadığını söylediğini gördü. @def:cgal-resolvent içindeki rezolventler bu fikri bir algoritmaya dönüştürür.

Asallarla gruplar arasındaki bağ daha sonra kuruldu. Dedekind, 1870'lerden başlayan ideal teorisi çalışmalarında $f$'nin $p$ modülünde çarpanlarına ayrılışını, bir kökün cisminin asal idealleriyle ilişkilendirdi. Frobenius 1880'de bir asala köklerin permütasyonunu bağladı ve kendi tanımladığı bölükler için yoğunluk teoremini ispatladı (@exr:cgal-frobenius-divisions). Makaleyi ancak 1896'da yayımladı [@frobenius1896] ve orada aynı permütasyonu Dedekind'in de bağımsız olarak bulduğunu belirtti. Frobenius, eşlenik sınıflarını içeren daha güçlü biçimi sanı olarak ortaya attı. Chebotarev bunu 1920'lerin başında ispatladı ve Almanca sürümü 1926'da çıktı [@chebotarev1926]. Artin, ispatının fikrini sınıf cismi teorisindeki karşılıklılık yasası için kullandı.

Hilbert [@hilbert1892], indirgenemezlik teoremini 1892'de ispatladı ve bununla her $n$ için grupları $S_n$ ve $A_n$ olan, $\mathbb{Q}$ üzerinde polinomlar buldu. Noether 1918'de genel yöntemin her grup için işleyip işlemediğini sordu. Shafarevich 1954'te her sonlu çözülebilir grubun $\mathbb{Q}$ üzerinde ortaya çıktığını ispatladı. 1980'lerde Belyi, Fried, Matzat ve Thompson'ın katılık yöntemi, aralarında Monster grubunun da bulunduğu sporadik basit grupların çoğunu gerçekledi. Mathieu grubu $M_{23}$ hâlâ açıktır [@malle1999]. Stauduhar, 1973'te rezolventlerle alt grup kafesinde aşağı doğru yürüme yöntemini verdi.

## Buradan nereye

Bölüm 11, her cismin bir cebirsel kapanışını kurar. Bölüm 12, $\mathbb{Q}$ üzerindeki bütün sonlu Galois genişlemelerini tek bir profinit grupta toplar. Bu dilde Kronecker-Weber teoremi, $\operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$ grubunun en büyük değişmeli bölüm grubunun $\varprojlim(\mathbb{Z}/n)^\times$ olduğunu söyler. Cebirsel sayılar teorisinde bir asalın Frobenius sınıfı, $p$'nin üzerindeki asal idealler aracılığıyla sayı cisimlerinin her Galois genişlemesi için tanımlanır. Chebotarev teoremi de o ortamda geçerlidir ve Artin'in karşılıklılık yasasıyla birlikte sınıf cismi teorisinin temelini oluşturur. @thm:cgal-chebotarev içindeki yoğunluk, Dirichlet teoremindeki gibi, cismin zeta fonksiyonundan ve onun $s = 1$ noktasındaki davranışından gelir.

Bilgisayar cebir sistemleri Galois gruplarını bu bölümün yöntemleriyle hesaplar. Grubu tahmin etmek için polinomu birçok asal modülünde çarpanlarına ayırırlar, sonra onu ispatlamak için rezolventleri ya da Stauduhar yöntemini kullanırlar. `galoisgroup` paketi, kübik ve dördüncü dereceden denklemler için ilk adımları yapar. Diskriminantları resültantla hesaplar, @alg:cgal-quartic içindeki dalı seçer ve ilk asalların modülündeki örüntüleri sayar. Mathlib'de [@mathlib2026] `Cubic.discr` bir kübik denklemin diskriminantıdır ve `Cubic.discr_eq_prod_three_roots` onu kök farklarının karelerinin çarpımı olarak yazar (@exr:cgal-lean-cubic-disc). `Polynomial.Gal` bir polinomun grubudur ve `Polynomial.Gal.galActionHom` onun köklere etkisidir.

## Başka kitaplar

[@dummitfoote2004, Kısım 14.6 ve 14.8], kübik ve dördüncü dereceden denklemlerin gruplarını diskriminant ve kübik rezolventle hesaplar, Dedekind teoremini ve Chebotarev teoremini örneklerle ifade eder. Serre [@serre1992, Bölüm 3], Hilbert'in indirgenemezlik teoremini ispatlar ve katılık yöntemine geçer. Malle ve Matzat [@malle1999], katılık yöntemini, $\mathbb{Q}$ üzerinde ortaya çıktığı bilinen grupların tablolarıyla ayrıntılı biçimde ele alır. Neukirch [@neukirch1999, Bölüm VII, Kısım 13], Chebotarev teoremini sayı cisimlerinin zeta fonksiyonları ve $L$-serileriyle ispatlar.
