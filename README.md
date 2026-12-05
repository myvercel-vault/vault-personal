```markdown
# Panduan Integrasi Mailgun: Cloudflare Workers & AWS

Dokumen ini menerangkan cara menyediakan Mailgun untuk menghantar e-mel melalui Cloudflare Workers dan mengujinya melalui terminal (AWS SSH).

---

## Langkah 1: Persediaan Akaun Mailgun
1. **Daftar Akaun:** Layari [Mailgun Signup](https://signup.mailgun.com/new/signup).
2. **Dapatkan API Key:**
   - Pergi ke **Settings** > **API Keys**.
   - Salin **Private API Key**.
3. **Persediaan Domain Sandbox:**
   - Pergi ke **Sending** > **Domains**.
   - Anda akan melihat domain sementara seperti `sandboxXXXXX.mailgun.org`.
   - **PENTING:** Untuk domain Sandbox, anda mesti menambah "Authorized Recipients" (e-mel anda sendiri) di bahagian kanan bawah halaman domain tersebut untuk menerima e-mel ujian.

---

## Langkah 2: Ujian Terminal (Guna SSH Client AWS)
Gunakan arahan `curl` ini di terminal AWS anda untuk memastikan API Key dan Domain anda berfungsi. Gantikan pembolehubah dengan maklumat anda:

```bash
curl --user 'api:YOUR_PRIVATE_API_KEY' \
  https://api.mailgun.net/v3/YOUR_SANDBOX_DOMAIN/messages \
  -F from='Excited User <mailgun@YOUR_SANDBOX_DOMAIN>' \
  -F to='YOUR_AUTHORIZED_EMAIL@example.com' \
  -F subject='Hello dari AWS Terminal' \
  -F text='Ini adalah ujian penghantaran e-mel pertama saya!'
```

---

## Langkah 3: Implementasi Cloudflare Workers
Cloudflare Workers menggunakan `fetch` untuk berinteraksi dengan API Mailgun. Berikut adalah kod contoh untuk `index.js` anda:

```javascript
export default {
  async fetch(request, env) {
    const MAILGUN_API_KEY = env.MAILGUN_API_KEY;
    const DOMAIN = env.MAILGUN_DOMAIN;

    const auth = btoa(`api:${MAILGUN_API_KEY}`);
    const formData = new FormData();
    formData.append('from', `Sistem <mailgun@${DOMAIN}>`);
    formData.append('to', 'your-email@example.com');
    formData.append('subject', 'Notifikasi Cloudflare Workers');
    formData.append('text', 'E-mel ini dihantar melalui Cloudflare Workers!');

    const response = await fetch(`https://api.mailgun.net/v3/${DOMAIN}/messages`, {
      method: 'POST',
      headers: {
        'Authorization': `Basic ${auth}`
      },
      body: formData
    });

    return new Response(await response.text());
  }
}
```

---

## Langkah 4: Pengurusan Rahsia (Secret Management)
Jangan masukkan API Key terus ke dalam kod GitHub anda. Gunakan arahan terminal ini untuk memasukkan data sensitif ke Cloudflare:

```bash
# Set API Key dalam Cloudflare Workers
npx wrangler secret put MAILGUN_API_KEY

# Set Domain dalam Cloudflare Workers
npx wrangler secret put MAILGUN_DOMAIN
```

---

## Langkah 5: Deployment via GitHub
1. Simpan kod anda di dalam repo GitHub.
2. Gunakan **Wrangler CLI** untuk deploy dari terminal AWS anda:

```bash
# Login ke Cloudflare
npx wrangler login

# Deploy projek
npx wrangler deploy
```
```

### Ringkasan Tindakan Anda:
1. **Di Mailgun:** Ambil API Key dan sahkan e-mel penerima (Authorized Recipients).
2. **Di Terminal AWS:** Jalankan arahan `curl` di atas untuk sahkan akaun aktif.
3. **Di Cloudflare Workers:** Gunakan fungsi `fetch` dengan `Authorization` header jenis `Basic` (Base64 encoded API Key).
4. **Di GitHub:** Pastikan `.env` atau API Key tidak dimuat naik ke repo awam; gunakan `wrangler secret` untuk keselamatan.
