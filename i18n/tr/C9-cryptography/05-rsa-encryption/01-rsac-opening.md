---
title: İki anahtar
source: content/C9-cryptography/05-rsa-encryption/01-rsac-opening.md
source_hash: "70bc4230"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Alice, Bob'a bir sır göndermek istiyor. Hiç karşılaşmamışlardır ve aralarındaki her söz, herkesin okuyabildiği bir hattan geçer. Bölüm 3'ün şifreleriyle bu olanaksızdır: anahtar ilk mesajdan önce iki tarafta da bulunmalıdır ve hat onu taşıyamaz. Bob'un anahtarı iki parçalıysa Bob problemi çözebilir. Birinci parçayı, yani açık anahtarı, herkes için yayımlar. İkinci parçayı, yani gizli anahtarı, saklar. Açık anahtarla herkes şifreleyebilir ve şifreyi yalnızca Bob çözebilir.

::: definition def:rsac-public-key-encryption (Açık anahtarlı şifreleme)
Şu üç verimli algoritmadan oluşan $(\mathrm{Gen}, \mathrm{Enc}, \mathrm{Dec})$ üçlüsüne **açık anahtarlı şifreleme şeması** (public-key encryption scheme) denir.

- $\mathrm{Gen}$, $1^\lambda$ alır ve bir açık anahtar ile bir gizli anahtardan oluşan bir $(pk, sk)$ ikilisi döndürür. Açık anahtar, mesajların sonlu bir $\mathcal{M}_{pk}$ kümesini belirler.
- $\mathrm{Enc}$, $pk$ ile bir $m \in \mathcal{M}_{pk}$ mesajı alır ve bir $c = \mathrm{Enc}(pk, m)$ şifreli metni döndürür. Kendine ait rastgele seçimler kullanabilir.
- $\mathrm{Dec}$, $sk$ ile bir $c$ kelimesi alır ve hiçbir rastgele seçim yapmadan bir mesaj ya da $\bot$ işaretini döndürür.

$\mathrm{Gen}$ algoritmasının döndürebileceği her $(pk, sk)$ ikilisi, her $m \in \mathcal{M}_{pk}$ ve $\mathrm{Enc}$ algoritmasının her rastgele seçimi için $\mathrm{Dec}(sk, \mathrm{Enc}(pk, m)) = m$ ise şema doğrudur.
:::

Şemanın algoritmaları simetrik bir şifreninkiyle aynı üç algoritmadır. Fark, kimin neyi bildiğindedir. Şifreleme yalnızca $pk$'yi gerektirir ve $pk$ herkese açıktır. Demek ki saldırgan $pk$'yi bilir ve istediği her mesajı şifreleyebilir. $\bot$ işareti, Bölüm 3'teki gibi, doğru bir şifreli metin olmayan bir kelimeye verilen cevaptır.

::: example ex:rsac-running-key (Örnek anahtar)
F1, RSA'yı şöyle betimler. $\mathrm{Gen}$ iki farklı $p$ ve $q$ asalı seçer ve $N = pq$ alır. $\gcd(e, (p - 1)(q - 1)) = 1$ olan bir $e$ seçer ve $ed \equiv 1 \pmod{(p - 1)(q - 1)}$ olan $d$'yi hesaplar. Açık anahtar $pk = (N, e)$, gizli anahtar $sk = (N, d)$'dir. O zaman $m, c \in \mathbb{Z}/N\mathbb{Z}$ için $\mathrm{Enc}(pk, m) = m^e \bmod N$ ve $\mathrm{Dec}(sk, c) = c^d \bmod N$ olur. Bu bölümde $d$'yi Carmichael fonksiyonu $\lambda_C(N)$ modülünde alıyoruz ve @sec:rsac-assumption bunun neden doğru olduğunu açıklıyor. Örnek anahtarımız şudur:
$$ p = 1019, \quad q = 1013, \quad N = 1032247, \quad e = 3, \quad d = 171703 . $$ {#eq:rsac-running-key}
Burada $p - 1 = 2 \cdot 509$ ve $q - 1 = 2^2 \cdot 11 \cdot 23$'tür, bu yüzden @prop:ord-carmichael-formula gereğince $\lambda_C(N) = \operatorname{lcm}(1018, 1012) = 515\,108$ ve $3 \cdot 171\,703 = 515\,109 = 1 + 515\,108$ olur. $m = 2024$ mesajının şifreli metni şudur:
$$ c = 2024^3 \bmod 1032247 = 461920 , $$ {#eq:rsac-running-ciphertext}
ve $461\,920^{171\,703} \bmod 1\,032\,247 = 2024$'tür. $\varphi(N) = 1\,030\,216$ modülünde 3'ün tersi $686\,811$'dir ve şifreyi aynı biçimde çözer.
:::

Örnekteki şemada hiçbir rastgele seçim yoktur. @sec:rsac-textbook bunun ölümcül bir kusur olduğunu gösterir ve ders kitabı RSA'sı adı bu biçimi belirtir. @sec:rsac-padding rastgele seçimi ekler. Önce bu kusuru görebilen bir tanıma ihtiyacımız vardır.

## İki oyun

Bölüm 1'deki gibi, güvenlik bir oyundur. $\mathcal{A}$ saldırganı iki mesaj seçer, birinin şifrelenmiş hâlini alır ve hangisi olduğunu tahmin eder. Yeni olan, $\mathcal{A}$'nın açık anahtarı başlangıçta almasıdır.

::: definition def:rsac-pke-security (Seçilmiş açık metinler ve seçilmiş şifreli metinler altında güvenlik)
$(\mathrm{Gen}, \mathrm{Enc}, \mathrm{Dec})$ açık anahtarlı bir şifreleme şeması olsun. Seçilmiş açık metinli oyun şöyle ilerler.

1. $\mathcal{C}$, $(pk, sk) \leftarrow \mathrm{Gen}(1^\lambda)$ ve $b \leftarrow \{0, 1\}$ çeker ve $\mathcal{A}$'ya $pk$'yi gönderir.
2. $\mathcal{A}$ aynı uzunlukta iki $m_0, m_1 \in \mathcal{M}_{pk}$ mesajı gönderir ve $c^* = \mathrm{Enc}(pk, m_b)$ meydan okumasını alır.
3. $\mathcal{A}$ bir $b'$ biti gönderir ve $b' = b$ ise kazanır.

Seçilmiş şifreli metinli oyunda $\mathcal{A}$ ayrıca, istediği anda, bir $c$ kelimesi gönderip $\mathrm{Dec}(sk, c)$ alabilir. Adım 2'den sonra $c = c^*$ sorgusuna izin verilmez.

Birinci oyundaki $\mathrm{Adv}(\mathcal{A}) = \lvert \Pr[b' = b] - \frac12 \rvert$ avantajı her verimli saldırgan için ihmal edilebilirse şema seçilmiş açık metinler altında güvenlidir, kısaca CPA güvenlidir. Aynısı ikinci oyunda geçerliyse şema seçilmiş şifreli metinler altında güvenlidir, kısaca CCA güvenlidir.
:::

Bunu @def:symc-cpa ile karşılaştırın. Orada $\mathcal{A}$ gizli anahtar altında şifrelemeler isteyebilir. Burada şifreleme anahtarı gizli değildir ve $\mathcal{A}$ istediği her $m$ için $\mathrm{Enc}(pk, m)$'yi kendisi hesaplar. Demek ki bir şifreleme kâhini yeni hiçbir şey vermezdi ve oyunda böyle bir kâhin yoktur. Seçilmiş şifreli metinli oyun, @def:symc-cca oyununun açık anahtarlı hâlidir. Şifre çözme sorguları, şifreli metinler hakkındaki soruları cevaplayan bir alıcıyı modeller.

::: proposition prop:rsac-deterministic (Rastgele seçim yapmayan bir şema başarısız olur)
$\mathrm{Enc}$ hiçbir rastgele seçim yapmasın ve $\mathcal{M}_{pk}$ içinde aynı uzunlukta iki farklı $m_0 \ne m_1$ mesajı bulunsun. O zaman tek bir şifreleme hesaplayan bir saldırganın seçilmiş açık metinli oyundaki avantajı $\frac12$'dir.
:::

::: proof
$\mathcal{A}$, $m_0, m_1$ gönderir ve $c^*$ alır. Açık anahtarla $c_0 = \mathrm{Enc}(pk, m_0)$'ı hesaplar ve $c^* = c_0$ ise $b' = 0$, aksi hâlde $b' = 1$ cevabını verir. $b = 0$ ise, $\mathrm{Enc}$ hiçbir rastgele seçim yapmadığı için $c^* = c_0$'dır. $b = 1$ ise $c^* = \mathrm{Enc}(pk, m_1) \ne c_0$'dır, çünkü doğruluk gereğince $\mathrm{Dec}(sk, c^*) = m_1 \ne m_0 = \mathrm{Dec}(sk, c_0)$ olur. Bu yüzden $\mathcal{A}$ her zaman haklı çıkar ve $\mathrm{Adv}(\mathcal{A}) = 1 - \frac12 = \frac12$ olur.
:::

İspat, sorgusu olmadan @prop:symc-deterministic ispatıdır. Demek ki ders kitabı RSA'sı CPA güvenli değildir. $c^* = 461\,920$'yi gören ve mesajın 2024 olduğundan şüphelenen herkes bunu $N$ modülünde tek bir küple kontrol eder.

## Tek mesaj yeter

Gerçek bir saldırgan birçok şifreli metin görür. $t$ ikilili oyunda $\mathcal{A}$, $pk$'yi alır ve sonra her biri aynı uzunlukta iki mesajdan oluşan en çok $t$ tane $(m_0^i, m_1^i)$ ikilisi gönderir. Her ikili için, bütün ikililerde aynı olan tek bir $b$ bitiyle $\mathrm{Enc}(pk, m_b^i)$ alır ve şifrelemeler bağımsız rastgele seçimler kullanır. Seçilmiş şifreli metinli biçimde şifre çözme de isteyebilir, ama bir ikiliye cevap olarak aldığı bir şifreli metin için isteyemez. Simetrik şifrelerde @prop:symc-many, bu oyunu tek ikiliye indirgemek için şifreleme kâhinini gerektirir. Açık anahtarla hiçbir kâhin gerekmez.

::: proposition prop:rsac-one-message (Tek mesaj yeter)
$\mathcal{A}$, en çok $t \ge 1$ ikilili oyunda bir saldırgan olsun. O zaman @def:rsac-pke-security oyununda, $\mathcal{A}$'yı bir kez çalıştıran, en çok $t - 1$ şifreleme hesaplayan ve avantajı şu olan bir $\mathcal{B}$ saldırganı vardır:
$$ \mathrm{Adv}(\mathcal{B}) = \frac{\mathrm{Adv}(\mathcal{A})}{t} . $$ {#eq:rsac-one-message}
Bu, seçilmiş açık metinler için geçerlidir; $\mathcal{B}$'nin $\mathcal{A}$'nın şifre çözme sorgularını sorduğu seçilmiş şifreli metinler için de geçerlidir. Demek ki CPA güvenli bir şema polinom sayıda mesaj için güvenlidir; CCA güvenli bir şema da seçilmiş şifreli metinli oyunda öyledir.
:::

İspat @exr:rsac-one-message alıştırmasıdır. $H_i$ hibriti ilk $i$ ikiliyi $m_1$ ile, diğer ikilileri $m_0$ ile cevaplar. $\mathcal{B}$ rastgele bir $i$ çeker, kendi meydan okumasını $i$ yerine koyar ve diğer $t - 1$ şifreli metni $pk$ ile hesaplar. O zaman @thm:secd-hybrid ve @prop:secd-two-forms, @eq:rsac-one-message eşitliğini verir. Seçilmiş şifreli metinli biçimde $\mathcal{A}$'nın sorguları $\mathcal{B}$ için izin verilen sorgulardır, çünkü $\mathcal{A}$ aldığı bir şifreli metni hiçbir zaman sormaz.

Uzun bir mesaj parçalara kesilir ve her parça şifrelenir. @prop:rsac-one-message gereğince CPA güvenli bir şema bu kullanımda güvenli kalır. Ne var ki açık anahtarlı şemalar yavaştır ve gerçek sistemler bu yolla yalnızca kısa bir anahtarı şifreler. @sec:rsac-hybrid bunu ele alır.

::: pitfall pit:rsac-one-way (Tersini almanın zor olması güvenlik değildir)
“$m^e \bmod N$'den $m$'yi hiç kimse bulamaz” cümlesi, tek yönlülük hakkında bir cümledir. $\mathcal{A}$'nın $m$'nin son bitini bulmasına ya da yukarıdaki gibi bir tahmini test etmesine izin verir. @def:rsac-pke-security, $m$ hakkında, uzunluğu dışında hiçbir bilginin dışarı çıkmamasını ister.
:::

::: check chk:rsac-opening
1. $m = 10$'u @eq:rsac-running-key ile verilen örnek anahtarla şifreleyin ve sonucun şifresini çözün.
2. Bir şema $r \leftarrow \{0, 1\}$ seçiyor ve $\mathrm{Enc}(pk, m) = (r, m^e \bmod N)$ gönderiyor. @prop:rsac-deterministic hâlâ uygulanır mı ve şema CPA güvenli midir?
3. $t = 4$ ikilili oyunda bir saldırganın avantajı $0.2$'dir. @prop:rsac-one-message tek mesaj için hangi avantajı verir?
:::
