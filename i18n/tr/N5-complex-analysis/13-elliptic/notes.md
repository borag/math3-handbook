---
title: Notlar
source: content/N5-complex-analysis/13-elliptic/notes.md
source_hash: "9b28b3a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Eliptik integraller geometriden ve mekanikten doğdu. Bir elipsin uzunluğu, lemniskatın yayı ve bir sarkacın periyodu, $p$ üçüncü ya da dördüncü dereceden olmak üzere $1/\sqrt{p(t)}$ integrallerine götürür. Euler ve Legendre bunlar arasında birçok bağıntı buldu. Gauss, $1$ ile $\sqrt2$ sayılarının aritmetik-geometrik ortalamasını hesapladı ve 30 Mayıs 1799'da bunun $\pi/\varpi$ değerine eşit olduğunu gördü. Günlüğüne bunun analizde yeni bir alan açacağını yazdı, ama bu konuda çok az şey yayımladı. David Cox bu hikâyeyi anlatır ve ortalamayı modüler fonksiyonlar teorisine kadar izler [@cox1984].

Niels Henrik Abel 1827'de integrali tersine çevirdi [@abel1827b]. İntegralin ters fonksiyonunu inceledi, onu karmaşık argümanlara genişletti ve iki bağımsız periyodu olduğunu buldu. Ayrıca @exr:ell-lemniscate alıştırmasındaki gibi, lemniskatı cetvel ve pergelle eşit yaylara böldü. Carl Gustav Jacob Jacobi, ters fonksiyonlar üzerine kendi teorisini 1829'da yayımladı [@jacobi1829]. Bu teoride fonksiyonların dönüşümleri ve teta serilerine açılımları vardır.

Joseph Liouville 1847'de özel bir ders dizisi verdi. Bu derslerde çift periyotlu bir fonksiyon başlangıç noktasıydı. Kutupsuz böyle bir fonksiyonun sabit olduğunu ispatladı ve @sec:ell-liouville kısmındaki sonuçları bundan çıkardı. Carl Wilhelm Borchardt bu derslerin notlarını 1880'de yayımladı [@borchardt1880]. Sınırlı tam fonksiyonlar üzerine teorem bugün de Liouville'in adını taşır. Aynı 1847 yılında Gotthold Eisenstein, eliptik fonksiyonları bir kafes üzerindeki toplamlardan kurdu ve bugün onun adını taşıyan çift serileri inceledi [@eisenstein1847].

Karl Weierstrass, 1860'lı yıllardan başlayarak $\wp$ fonksiyonunu, diferansiyel denklemini ve $g_2$ ile $g_3$ değişmezlerini derslerinin temeli yaptı. Bunları kendisi yayımlamadı. Hermann Amandus Schwarz bu derslerin formüllerini bir araya getirdi [@schwarz1893]. Henry McKean ve Victor Moll'un kitabı, bütün konuyu karmaşık analiz yönünden ele alır: tordan modüler gruba ve lemniskata kadar [@mckeanmoll1997].

## Buradan nereye

Rasyonel sayılar üzerindeki eliptik eğriler, sayı teorisinin merkezî bir konusudur. Noktaları sonlu üreteçli bir grup oluşturur ve @sec:ell-curves kısmındaki grup yasası bu teorinin başlangıcıdır. Modüler grup ve @sec:ell-modular kısmındaki $j$ fonksiyonu, modüler fonksiyonların ve modüler formların ilk örneğidir. $G_k(\tau)$ serileri $k$ ağırlıklı modüler formlardır ve $j$ fonksiyonu, $q = e^{2\pi i \tau}$ cinsinden $j(\tau) = q^{-1} + 744 + 196884 q + \cdots$ açılımına sahiptir. Tor, cinsi $1$ olan kompakt bir Riemann yüzeyidir ve uniformizasyon teoremi bütün Riemann yüzeylerini benzer biçimde ele alır.

## Başka kitaplar

[@ahlfors1979, Bölüm 7], eliptik fonksiyonları $\wp$, diferansiyel denklem ve $\lambda$ modüler fonksiyonu ile ele alır. [@steinshakarchi2003, Bölüm 9], $\wp$ fonksiyonunu ve Eisenstein serilerini $q$ cinsinden açılımlarıyla birlikte işler. [@serre1973, Bölüm VII], modüler grubu, temel bölgesini ve modüler formları işler ve $j$ fonksiyonunun örten olduğunu ispatlar. [@mckeanmoll1997] bu bölümün hepsini ve ayrıca aritmetik-geometrik ortalamayı işler.

Mathlib'de [@mathlib2026] bir kafes, `PeriodPair.lattice` ile birlikte bir `PeriodPair` ile verilir. $\wp$ fonksiyonu `PeriodPair.weierstrassP` adını taşır; `PeriodPair.periodic_weierstrassP` ve `PeriodPair.weierstrassP_neg` ile birlikte gelir ve türevi `PeriodPair.derivWeierstrassP` olur. Değişmezler `PeriodPair.g₂` ve `PeriodPair.g₃` adını taşır ve `PeriodPair.derivWeierstrassP_sq`, @thm:ell-differential-equation teoremidir. Temel bölge `ModularGroup.fd` adını taşır ve `ModularGroup.exists_smul_mem_fd`, @prop:ell-fundamental-domain önermesinin ilk iddiasıdır. Kübik eğriler `WeierstrassCurve` ile, `WeierstrassCurve.IsElliptic` koşuluyla, `WeierstrassCurve.j` değişmeziyle ve `WeierstrassCurve.Affine.Point` nokta grubuyla gösterilir. Eliptik fonksiyonlar için Liouville ve Abel teoremleri, @thm:ell-rational-in-wp, @thm:ell-addition ve @thm:ell-uniformization henüz Mathlib'de yoktur.

## Bağlantılar

A3, kafesleri grup olarak ve $\mathbb{C}/\Lambda$ gibi grup bölümlerini ele alır. T4, rasyonel sayılar üzerindeki eliptik eğrileri ele alır ve @sec:ell-curves kısmındaki grup yasası bunların başlangıcıdır. T7, $G_k(\tau)$ ve $j$ fonksiyonlarının açtığı konu olan modüler formları ele alır. G6, toru cinsi $1$ olan bir Riemann yüzeyi olarak ele alır.
