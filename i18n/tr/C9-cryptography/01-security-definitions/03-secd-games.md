---
title: Güvenlik oyunları ve avantaj
source: content/C9-cryptography/01-security-definitions/03-secd-games.md
source_hash: "b3f6e536"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Saldırgan iki mesaj seçsin: ATTACKATDAWN ve RETREATSOUTH. Bunlardan hilesiz bir madenî parayla seçilen birini, bir yerine koyma şifresi ve düzgün dağılımlı bir anahtarla şifreleriz. Saldırgan şifreli metni görür ve hangi mesaj olduğunu söyler. Birinci mesajda A harfi dört kez geçer, ikincisinde ise hiçbir harf üç kereden fazla geçmez. Bir yerine koyma bu sayıları korur. Bu yüzden saldırgan dört kez geçen bir işaret arar ve her seferinde haklı çıkar. Körlemesine bir tahmin ise zamanın yarısında doğrudur.

Bu yarışma, saldırganın ne yapabileceğini, ne gördüğünü ve ne zaman kazandığını belirler.

::: definition def:secd-game (Güvenlik oyunu)
Birbirine mesaj gönderen iki oyunculu bir rastgele deneye **güvenlik oyunu** (security game) denir. Meydan okuyan $\mathcal{C}$, sabit ve herkese açık kurallara uyar ve rastgele seçimlerini gizlice yapar. Saldırgan $\mathcal{A}$, herhangi bir olasılıksal algoritmadır ya da belirtilen bir sınıftaki herhangi bir olasılıksal algoritmadır. Kuralları bilir, $\mathcal{C}$'nin mesajlarını görür ve başka hiçbir şey görmez. Sonunda kurallar, $\mathcal{C}$'nin seçimlerine ve $\mathcal{A}$'nın çıktısına bakarak $\mathcal{A}$'nın kazanıp kazanmadığına karar verir.

Bir tahmin oyununda $\mathcal{C}$ başlangıçta gizli bir $b \leftarrow \{0, 1\}$ biti çeker ve $\mathcal{A}$'nın çıktısı bir $b'$ bitidir. $b' = b$ ise saldırgan kazanır.
:::

::: definition def:secd-advantage (Avantaj)
Bir tahmin oyununda **saldırganın avantajı** (advantage of an adversary), saldırgan $\mathcal{A}$ olmak üzere, şudur:
$$ \mathrm{Adv}(\mathcal{A}) = \lvert \Pr[b' = b] - \tfrac12 \rvert . $$ {#eq:secd-advantage}
$\mathcal{A}$'nın anahtar gibi bir dizgiyi bulması gereken bir oyunda avantaj $\Pr[\mathcal{A} \text{ kazanır}]$ olasılığıdır. Olasılıklar, her iki oyuncunun bütün rastgele seçimleri üzerinden alınır.
:::

$0.9$ olasılıkla yanılan bir saldırgan, $0.9$ olasılıkla haklı çıkan bir saldırgan kadar tehlikelidir, çünkü cevabını tersine çevirebilir. Mutlak değer ikisini de aynı sayar.

::: definition def:secd-one-message (Tek mesajlı oyun)
Bir şifrenin mesajları sabit bir uzunlukta olsun. Tek mesajlı oyun şöyle ilerler.

1. $\mathcal{A}$, kendi seçtiği iki mesajı, $m_0, m_1 \in \mathcal{M}$ mesajlarını gönderir.
2. $\mathcal{C}$, $b \leftarrow \{0, 1\}$ ve $k \leftarrow \mathrm{Gen}$ çeker ve $c = \mathrm{Enc}(k, m_b)$ gönderir.
3. $\mathcal{A}$ bir $b'$ biti gönderir ve $b' = b$ ise kazanır.
:::

@fig:secd-game oyunun iki dünyasını gösteriyor. Saldırgan bir şifreli metin görür. İkinci bir şifreli metin isteyemez; bu hakkı ona Bölüm 3 verir. Mesajların uzunluğu aynıdır, çünkü bir şifre mesajın uzunluğunu gizlemez.

::: figure fig:secd-game {fig=c9-secd-game width=0.95}
Tek mesajlı oyunun iki dünyası. Saldırgan her iki dünyada da aynı iki mesajı gönderir ve bir şifreli metin görür. $b = 0$ dünyasında şifreli metin $m_0$ mesajını, $b = 1$ dünyasında ise $m_1$ mesajını taşır. Saldırgan hangi dünyada olduğunu söylemek zorundadır.
:::

::: example ex:secd-substitution-game (Tek mesajlı oyunda harf sayıları)
Oyunu 12 harfli kelimeler üzerinde yerine koyma şifresiyle oynayın. Açılış paragrafındaki saldırgan $m_0 = \texttt{ATTACKATDAWN}$ ve $m_1 = \texttt{RETREATSOUTH}$ gönderir. Sıralanmış harf sayıları $4, 3, 1, 1, 1, 1, 1$ ($m_0$ için) ve $3, 2, 2, 1, 1, 1, 1, 1$ ($m_1$ için) biçimindedir. Saldırgan $b' = 0$ cevabını, $c$ içinde bir harf dört kez geçiyorsa verir; diğer durumda $b' = 1$ cevabını verir. Her zaman kazanır, bu yüzden avantajı $1/2$'dir ve bu, mümkün olan en büyük değerdir.

Başka bir saldırgan DAWN ve MIST gönderir. Her kelimede dört farklı harf vardır, bu yüzden düzgün dağılımlı bir anahtar altında her iki şifreli metin de dört farklı harften oluşan kelimeler arasında düzgün dağılımlıdır. O hâlde gizli bit $c$'den bağımsızdır ve avantaj 0'dır. Bir şifreyi en iyi saldırganı kırar. Kötü bir mesaj çifti yeterlidir.
:::

Birçok ispat bir bit çekmez. $\mathcal{A}$'nın $b = 0$ dünyasında yaptığını $b = 1$ dünyasında yaptığıyla karşılaştırır. İki biçim arasında 2 çarpanı kadar fark vardır.

::: proposition prop:secd-two-forms (Tahmin ve iki dünya)
Bir tahmin oyununda $p_0 = \Pr[b' = 1 \mid b = 0]$ ve $p_1 = \Pr[b' = 1 \mid b = 1]$ olsun. O zaman şunlar geçerlidir:
$$ \Pr[b' = b] - \tfrac12 = \tfrac12 (p_1 - p_0), \qquad \mathrm{Adv}(\mathcal{A}) = \tfrac12 \lvert p_1 - p_0 \rvert . $$ {#eq:secd-two-forms}
:::

İspat, toplam olasılık kuralıyla bir satır sürer ve @exr:secd-two-forms alıştırmasıdır. Örnekteki birinci saldırgan için $p_0 = 0$ ve $p_1 = 1$ olur. Fark 1, avantaj $1/2$'dir. Başka kitaplar öbür biçimi kullanabilir.

Oyun, mükemmel gizliliğin yeni bir biçimini verir. Bu biçimde mesajların dağılımının yerini bir saldırgan alır.

::: proposition prop:secd-perfect-game (Bir oyun olarak mükemmel gizlilik)
Bir şifre, ancak ve ancak süresinde hiçbir sınır olmayan her saldırganın tek mesajlı oyundaki avantajı 0 ise mükemmel gizliliğe sahiptir.
:::

::: proof
Şifre mükemmel gizliliğe sahip olsun. $\mathcal{A}$'nın rastgele seçimlerini sabit tutalım. O zaman $m_0$ ve $m_1$ sabittir ve $b'$, $c$'nin bir fonksiyonudur. @prop:secd-perfect-forms içindeki 3. biçim gereğince $c$ her iki dünyada aynı dağılıma sahiptir, bu yüzden bu seçimler için $p_1 = p_0$ olur. $\mathcal{A}$'nın seçimleri üzerinden ortalama almak $p_1 = p_0$ verir ve avantaj 0'dır.

Şimdi şifre mükemmel gizliliğe sahip olmasın. 3. biçim gereğince öyle $m, m'$ mesajları ve öyle bir $c_0$ şifreli metni vardır ki $\Pr[\mathrm{Enc}(K, m) = c_0] \ne \Pr[\mathrm{Enc}(K, m') = c_0]$ olur. Saldırgan $m_0 = m$ ve $m_1 = m'$ gönderir; $c = c_0$ ise 1, değilse 0 cevabını verir. O zaman $p_0$ ve $p_1$ bu iki olasılıktır ve $\mathrm{Adv}(\mathcal{A}) = \lvert p_1 - p_0 \rvert / 2 > 0$ olur.
:::

Bu biçim zayıflatılabilir. @sec:secd-efficient kısmı $\mathcal{A}$'nın süresini sınırlar ve 0 yerine küçük bir avantaja izin verir. $\mathcal{A}$'ya başka şifreli metinler gibi daha fazla şey de gösterebiliriz. Sonraki her bölüm kendi oyununu seçer.

::: check chk:secd-games
1. Bir saldırgan $c$'yi dikkate almıyor ve her zaman $b' = 1$ cevabını veriyor. $p_0$, $p_1$, $\Pr[b' = b]$ değerlerini ve avantajı bulun.
2. Bir saldırgan için $p_0 = 0.7$ ve $p_1 = 0.3$. Cevabı ne sıklıkla doğrudur, avantajı nedir ve $0.7$ olasılıkla haklı çıkar hâle nasıl gelir?
3. İki harfli kelimeler üzerindeki kaydırma şifresine karşı avantajı $1/2$ olan bir saldırgan verin.
:::
