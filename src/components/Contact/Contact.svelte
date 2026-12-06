<script>
 export let contact;
 import {SiGmail as Gmail, SiGithub as Github, SiX as Twitter} from '@icons-pack/svelte-simple-icons';
let size = 12
</script>
<style>
  @import './Contact.css';
</style>
<section>
  <article><a href="tel:+31634336711">#   +31 6 343 36 711</a></article>
  <nav>
    <!-- {#each contact as contact}
    <li>
      <a href={contact.link} target="_blank"
        >{contact.name}</a
      >
    </li>
    {/each} -->
    <li>
      <Gmail color="#D14836" {size}/> : <a href={contact[0].link} target="_blank"
        >{contact[0].name}</a
      >
    </li>
    <li>
      <Twitter color="#1DA1F2" {size}/> : <a href={contact[1].link} target="_blank"
        >{contact[1].name}</a
      >
    </li>
    <li>
      <Github color="#181717" {size}/> : <a href={contact[2].link} target="_blank"
        >{contact[2].name}</a
      >
    </li>
    <li>
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" width={size} height={size} fill="#0077B5" aria-label="LinkedIn"><rect x="2" y="9" width="4" height="13"/><circle cx="4" cy="4.5" r="2.3"/><path d="M9 9h3.8v1.8c.6-1.1 2-2.1 4-2.1 4 0 4.7 2.6 4.7 6V22h-4v-6.2c0-1.5 0-3.3-2-3.3s-2.5 1.6-2.5 3.2V22H9z"/></svg> : <a href={contact[3].link} target="_blank"
        >{contact[3].name}</a
      >
    </li>
  </nav>
</section>
