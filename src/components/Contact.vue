<template>
    <div class="contact-form fade-in" id="contact">
        <h2>Contact Me</h2>
        <form action="#" method="post">
            <input type="text" name="name" placeholder="Nama Anda" required>
            <input type="email" name="email" placeholder="Email Anda" required>
            <textarea name="message" rows="5" placeholder="Pesan Anda..." required></textarea>
            <button type="submit">Kirim</button>
        </form>
    </div>
</template>

<script>
export default {
    name: 'Contact'
}
</script>