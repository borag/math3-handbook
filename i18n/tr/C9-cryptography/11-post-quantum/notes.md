---
title: Notlar
source: content/C9-cryptography/11-post-quantum/notes.md
source_hash: "e3473613"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

McEliece, Goppa kodlarından yapılan şemasını 1978'de önerdi ve örnek kodunun uzunluğu daha o zaman 1024'tü [@mceliece1978]. Fujisaki ve Okamoto dönüşümlerini 1999'da verdi; dergi sürümü 2013'te çıktı [@fujisakiokamoto2013]. Hofheinz, Hövelmanns ve Kiltz onu, şifre çözmenin başarısız olmasına izin veren kesin sınırlarla iki adıma ayırdı [@hhk2017]. FIPS 203, ML-KEM'in içindeki dönüşüm için iki makaleye de atıf yapar [@fips203].

Lyubashevsky vazgeçmeli imzaları 2009'da, @thm:pqcs-aborts teoremindeki gibi düzgün kutularla ortaya koydu [@lyubashevsky2009]. 2012'de normal dağılımlı biçimi verdi [@lyubashevsky2012]. FIPS 204, yapısının kaynağı olarak iki makaleyi de gösterir [@fips204].

Regev hatalarla öğrenmeyi 2005'te tanımladı; dergi sürümü 2009'da çıktı [@regev2009]. Lyubashevsky, Peikert ve Regev halkalar üzerindeki biçimi, K-PKE'nin izlediği $\mathbb{Z}_q[X]/(X^n + 1)$ üzerindeki şemayla birlikte, EUROCRYPT 2010'da verdi; dergi sürümü 2013'te çıktı [@lpr2013]. Langlois ve Stehlé, SIS ve LWE'nin yalın biçimleri ile halka biçimleri arasında yer alan modül biçimlerini tanımladı ve bunların, modül kafesleri üzerindeki en kötü durum problemleri kadar zor olduğunu ispatladı [@langloisstehle2015]. Kyber ve Dilithium bu modül biçimlerini kullanır; FIPS 203 ve 204 onların üçüncü tur belirtimlerinden yapıldı [@kyberspec2021; @dilithiumspec2021].

NIST 20 Aralık 2016'da öneri çağrısı yaptı [@nistpqctimeline2026] ve 82 başvuru aldı [@nistir8240]. 5 Temmuz 2022'de dört şema seçti [@nistpqc2022] ve 13 Ağustos 2024'te FIPS 203, 204 ve 205'i yayımladı. Yarışma sırasında Rainbow, anahtarını bir dizüstü bilgisayarda iki günden biraz fazla süren bir saldırıya kaptırdı [@nistir8413], izojeni şeması SIKE ise Castryck ve Decru'nun saldırısına yenik düştü [@castryckdecru2023].

## Buradan nereye

@sec:pqcs-next, NIST'in hâlâ yaptığı işleri sıralar: Falcon'dan FN-DSA, kodlardan HQC ve ek çağrının yeni imzaları. Bunların her birinin kendi güvenlik ispatı ve kendi başarısızlık biçimleri vardır, bu yüzden bu bölümün yöntemi onlara da uygulanır: zor problemi, dönüşümü ve boyutları okuyun. Oradaki hibrit değişim bu bölümü Bölüm 8'in protokollerine bağlar. @sec:pqcs-link-d5 kısmındaki kodlar D5'e geri götürür.

## Başka kitaplar

[@katzlindell2020, Bölüm 14] kuantum sonrası kriptografiyi bir ders kitabı düzeyinde işler. [@peikert2016], ML-KEM ve ML-DSA'nın arkasındaki kafes problemlerini ve ispatlarını derler. Üç standart [@fips203; @fips204; @fips205] her parametre, bayt biçimi ve kontrol için kesin başvuru kaynağıdır; uzundurlar ve okur onların Kısım 3'teki genel bakışlarıyla başlamalıdır.
