---
title: Bir anahtar altında birçok mesaj
source: content/C9-cryptography/03-symmetric-encryption/02-symc-cpa.md
source_hash: "e70be68d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mayıs 1942'de Amerika Birleşik Devletleri Donanması bir Japon kodunun bazı kısımlarını okuyabiliyordu. Sıradaki hedef AF denen bir yerdi ve analistler bunun Midway olduğunu düşünüyordu. Midway'e, suyunun azaldığını açık metinle bildirmesini söylediler. Kısa süre sonra bir Japon mesajı AF'nin suyunun az olduğunu söyledi [@katzlindell2020, Bölüm 3]. Analistler kodun daha fazlasını kırmamıştı. Düşmana, kendi seçtikleri bir metni şifreletmişlerdi.

Bölüm 1'in tek mesajlı oyununda bunun yeri yoktur. Onun saldırganı bir şifreli metin görür ve başka hiçbir şey görmez. Şimdi ona şifreli metin isteme izni veriyoruz.

::: definition def:symc-cpa (Seçilmiş açık metinler altında güvenlik)
Mesajları bir ya da daha çok uzunlukta olan bir şifre verilsin. Seçilmiş açık metinli oyun şöyle ilerler.

1. $\mathcal{C}$, $k \leftarrow \mathrm{Gen}(1^\lambda)$ ve $b \leftarrow \{0, 1\}$ çeker.
2. $\mathcal{A}$, $1^\lambda$'yı alır. Birbiri ardınca $m$ mesajları gönderebilir ve her biri için $\mathrm{Enc}(k, m)$'yi alır. $\mathrm{Enc}$ her seferinde yeni rastgele seçimler yapar.
3. $\mathcal{A}$ seçtiği bir anda, bir kez, aynı uzunlukta bir $m_0, m_1$ mesaj çifti gönderir ve $c = \mathrm{Enc}(k, m_b)$ meydan okumasını alır. Bundan önce ve sonra adım 2'yi sürdürebilir.
4. $\mathcal{A}$ bir $b'$ biti gönderir ve $b' = b$ ise kazanır.

Her verimli saldırgan için $\lvert \Pr[b' = b] - \frac12 \rvert$ avantajı ihmal edilebilirse, şifrenin **seçilmiş açık metin güvenliği** (chosen-plaintext security), yani CPA güvenliği vardır.
:::

Saldırgan istediği bütün şifreli metinleri ve meydan okumayı görür. $k$'yi, $b$'yi ve $\mathcal{C}$'nin rastgele seçimlerini görmez. Adım 2'de $m_0$'ın kendisini gönderebilir ve bu, bütün bir şifre sınıfını kırar.

::: proposition prop:symc-deterministic (Rastgele seçimleri olmayan bir şifre başarısız olur)
$\mathrm{Enc}$ hiçbir rastgele seçim yapmasın ve şifrenin aynı uzunlukta iki farklı mesajı olsun. O zaman adım 2'de bir sorgusu olan bir saldırganın seçilmiş açık metinli oyundaki avantajı $\frac12$'dir.
:::

İspat @exr:symc-deterministic alıştırmasındadır. Saldırgan $m_0$'ın şifrelenmesini ister ve karşılaştırır. Demek ki @def:symc-stream-cipher biçimindeki bir akış şifresi bir mesaj için güvenlidir ve CPA güvenliği yoktur. Böyle bir şifreyle her gün “evet” ya da “hayır” gönderen kişi, cevabın hangi günlerde aynı olduğunu gösterir. Aynı mesajın birçok şifreli metni olmalıdır ve $\mathrm{Enc}$ bunlardan birini rastgele seçmeli ya da her seferinde yeni bir nonce kullanmalıdır.

## Birden çok çift

Gerçek bir saldırgan tek bir meydan okumayı beklemez. Gördüğü her mesaj, aklındaki iki mesajdan biri olabilir. $q$ çiftli oyunda saldırgan, her biri aynı uzunlukta iki mesajdan oluşan en çok $q$ tane $(m_0^i, m_1^i)$ çifti gönderir ve her biri için, aynı $b$ bitiyle, $\mathrm{Enc}(k, m_b^i)$'yi alır. Adım 2 yoktur, çünkü iki eşit mesajdan oluşan bir çiftin etkisi aynıdır.

::: proposition prop:symc-many (Bir çift yeterlidir)
$\mathcal{A}$, en çok $q \ge 1$ çiftli oyunda bir saldırgan olsun. O zaman seçilmiş açık metinli oyunda, bir çift ve en çok $q - 1$ mesaj gönderen, $\mathcal{A}$'yı bir kez çalıştıran ve avantajı şu olan bir $\mathcal{B}$ saldırganı vardır:
$$ \mathrm{Adv}(\mathcal{B}) = \frac{\mathrm{Adv}(\mathcal{A})}{q} . $$ {#eq:symc-many}
Demek ki CPA güvenliği olan bir şifre, polinom sayıda çiftli oyunda da güvenlidir.
:::

İspatı @exr:symc-many ister. $H_i$ hibriti ilk $i$ çifti $m_1$ mesajıyla, diğerlerini $m_0$ ile cevaplar ve $\mathcal{B}$ kendi meydan okumasını rastgele bir yere koyar. Tek mesajlı oyunda böyle bir ispat başarısız olur. Orada $\mathcal{B}$, anahtarı bilmediği için, diğer $q - 1$ şifreli metni hesaplayamazdı. Burada onları isteyebilir.

Uzun bir mesaj da kapsanır. Onu $q$ parçaya bölün ve her parçayı şifreleyin. İki uzun mesaj $q$ çift olur.

## Sözde rastgele bir fonksiyonla şifreleme

Şimdi oyundan geçen bir şifre kuruyoruz. Hiçbir verimli $\mathcal{D}$ ayırt edicisi, anahtarlı bir $F_k \colon \{0, 1\}^n \to \{0, 1\}^{\ell}$ fonksiyonunu düzgün dağılımlı rastgele bir $R$ fonksiyonundan, ihmal edilebilir bir avantaj dışında, ayırt edemiyorsa bu fonksiyon sözde rastgeledir. Burada $\mathcal{D}$ kendi seçtiği yerlerdeki değerleri sorabilir ve avantajı $\lvert \Pr[\mathcal{D}^{F_k} = 1] - \Pr[\mathcal{D}^{R} = 1] \rvert$'dir. Fonksiyon her girdi için bir anahtar akışı verir. O hâlde girdiyi rastgele seçin ve birlikte gönderin:
$$ \mathrm{Enc}(k, m) = \bigl(r,\; F_k(r) \oplus m\bigr) \ \text{ burada } r \leftarrow \{0, 1\}^n, \qquad \mathrm{Dec}(k, (r, y)) = F_k(r) \oplus y . $$ {#eq:symc-prf-encryption}

::: theorem thm:symc-prf-encryption (Sözde rastgele bir fonksiyonla şifreleme)
$F$, girdi uzunluğu $n(\lambda)$, $n(\lambda) \ge \lambda$ koşulunu sağlayan sözde rastgele bir fonksiyon olsun. O zaman @eq:symc-prf-encryption şifresinin CPA güvenliği vardır.

Kesin biçimiyle: en çok $q$ çiftli oyundaki her $\mathcal{A}$ saldırganı için, $F$'ye karşı öyle bir $\mathcal{D}$ ayırt edicisi vardır ki şu geçerlidir:
$$ \mathrm{Adv}(\mathcal{A}) \le \mathrm{Adv}(\mathcal{D}) + \frac{q(q-1)}{2^{n+1}} . $$ {#eq:symc-prf-bound}
$\mathcal{D}$, $\mathcal{A}$'yı bir kez çalıştırır, en çok $q$ sorgu sorar ve bir bit ile $n$ bitlik $q$ kelime çeker.
:::

::: proof
Üç oyun kullanırız. Her birinde $W$, $\mathcal{A}$'nın kazanması olayıdır.

Oyun 0, $q$ çiftli oyundur. $i$ numaralı cevap $(r_i, F_k(r_i) \oplus m_b^i)$'dir.

Oyun 1 aynıdır, ama $F_k$'nin yerini düzgün dağılımlı bir $R$ fonksiyonu alır. $\mathcal{D}$ ayırt edicisinin, $F_k$ ya da $R$ olan bir fonksiyona erişimi vardır. $b$'yi ve $r_i$ kelimelerini kendisi çeker, anahtar akışlarını fonksiyonundan alır ve $\mathcal{A}$ için meydan okuyanı oynar. $\mathcal{A}$ kazanırsa 1 döndürür. $F_k$ ile saldırgan oyun 0'da, $R$ ile oyun 1'dedir. Demek ki $\lvert \Pr_0[W] - \Pr_1[W] \rvert = \mathrm{Adv}(\mathcal{D})$ olur.

Oyun 2, her $i$ için, $r_i$ daha önce geçmiş olsa bile, anahtar akışı olarak düzgün dağılımlı yeni bir $u_i$ kelimesi kullanır. $E$, bazı $i \ne j$ için $r_i = r_j$ olması olayı olsun. $E$ dışında $R(r_i)$ değerleri bağımsız ve düzgün dağılımlı kelimelerdir, çünkü $R$ farklı yerlerde sorulur. Demek ki aynı rastgele seçimlerle çalıştırılan oyun 1 ve oyun 2, $E$ dışında aynıdır. @lem:secd-difference ve @eq:secd-repeats sayımı gereğince şu geçerlidir:
$$ \lvert \Pr\nolimits_1[W] - \Pr\nolimits_2[W] \rvert \le \Pr[E] \le \frac{q(q-1)}{2^{n+1}} . $$
Oyun 2'de her $u_i \oplus m_b^i$ düzgün dağılımlıdır ve $b$'den ve $\mathcal{A}$'nın daha önce gördüğü her şeyden bağımsızdır. Demek ki $b'$, $b$'den bağımsızdır ve $\Pr_2[W] = \frac12$'dir. Üçgen eşitsizliği @eq:symc-prf-bound sınırını verir.

Verimli bir $\mathcal{A}$ için $q$ sayısı en çok $\lambda$'nın bir polinomu kadardır ve $n \ge \lambda$'dır. Bu yüzden iki terim de ihmal edilebilirdir. $q - 1$ mesajlı, seçilmiş açık metinli bir oyun, $q - 1$ çiftinin bileşenleri eşit olan $q$ çiftli bir oyundur, bu yüzden sınır onu da kapsar.
:::

İspat, bu bölümdeki ispatların büyük kısmının biçimindedir. Önce anahtarlı fonksiyonun yerine rastgele bir fonksiyon koyun. Sonra bir girdinin tekrarlanması olan kötü olayı sınırlayın. Bu olayın dışında geriye yalnızca tek kullanımlık anahtarlar kalır.

İkinci terim ispatın bir zayıflığı değildir. $r_i = r_j$ olduğunda saldırganın elinde aynı anahtar akışı altında iki metin vardır ve @eq:symc-two-time uygulanır.

::: example ex:symc-collision (Doğum günü sınırında bir saldırı)
$n = 16$ ve düzgün dağılımlı bir $R$ fonksiyonu alın; böylece $\mathrm{Adv}(\mathcal{D})$ terimi 0 olur. Saldırgan $i = 1, \ldots, 300$ için $(0, i)$ çiftlerini gönderir; burada $i$, $\ell \ge 9$ bitlik bir kelime olarak yazılır. İki cevapta $r_i = r_j$ ise ikinci parçalarını toplar. Toplam $b = 0$ dünyasında $0$, $b = 1$ dünyasında ise $i \oplus j \ne 0$'dır, bu yüzden $b$'yi bilir. Hiçbir $r$ tekrarlanmazsa yazı tura atarak cevap verir.

Bir tekrarın olasılığı, @prop:birthday gereğince, $1 - \prod_{i=0}^{299} (1 - i/2^{16}) = 0.496$'dır. Demek ki avantaj $0.248$'dir. Teoremin sınırı $300 \cdot 299 / 2^{17} = 0.684$'tür.
:::

$n = 128$ ile aynı terim $q = 2^{32}$ mesaj için yaklaşık $2^{-65}$, $q = 2^{48}$ için yaklaşık $2^{-33}$'tür. Bugün 128 bitlik blok uzunluklarının standart olmasının nedeni budur.

Sınır, bir sayacın neye yaradığını da gösterir. $r_i$ girdileri $1, 2, 3, \ldots$ ise hiçbiri tekrarlanmaz ve ikinci terim 0'dır. Bu şifre için bir nonce yeterlidir ve onun rastgele olması gerekmez. Başka şifreler için, @sec:symc-modes kısmında göreceğimiz gibi, rastgele olması gerekir.

::: pitfall pit:symc-cpa-scope (Tanımın söylemediği şey)
CPA güvenliği okumaktan söz eder. Bir saldırganın bir şifreli metni değiştiremeyeceğini söylemez ve @eq:symc-prf-encryption her bitin değiştirilmesine izin verir. Bir mesajın uzunluğunu ya da bir mesajın gönderilmiş olduğunu da gizlemez.
:::

::: check chk:symc-cpa
1. @eq:symc-prf-encryption şifresinde gönderen, $r$'yi ilk gün bir kez çekiyor ve bütün mesajlar için kullanıyor. @prop:symc-deterministic ne söyler?
2. Tanım $m_0$ ve $m_1$'in uzunluğunun aynı olmasını neden ister?
3. Bir anahtar $n = 128$ ile $2^{40}$ mesaj şifreliyor. @eq:symc-prf-bound sınırının ikinci terimini ikinin bir kuvvetiyle sınırlayın.
:::
