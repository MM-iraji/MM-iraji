<p align="center">
  <strong>English</strong> &nbsp; / &nbsp; <a href="https://github.com/MM-iraji/MM-iraji/blob/main/README.ja.md">日本語</a>
</p>

<h1 align="center">Mohammad Mehdi Iraji</h1>

<p align="center">
  <strong>Cybersecurity student</strong> &nbsp;·&nbsp; Computer networking &nbsp;·&nbsp; Linux<br>
  <a href="mailto:mmiraji.sama@gmail.com">mmiraji.sama@gmail.com</a>
</p>

<p align="center">
  ⚫ &nbsp; <strong>夏油 傑</strong> &nbsp; · &nbsp; <em>Geto captures curses. I capture packets.</em>
</p>

<h3 align="center">Languages &amp; web</h3>

<p align="center">
  <img src="./icons/Python-Dark.svg" width="42" height="42" alt="Python" title="Python">&nbsp;
  <img src="./icons/JavaScript.svg" width="42" height="42" alt="JavaScript" title="JavaScript">&nbsp;
  <img src="./icons/CS.svg" width="42" height="42" alt="C#" title="C#">&nbsp;
  <img src="./icons/C.svg" width="42" height="42" alt="C" title="C">&nbsp;
  <img src="./icons/HTML.svg" width="42" height="42" alt="HTML5" title="HTML5">&nbsp;
  <img src="./icons/CSS.svg" width="42" height="42" alt="CSS3" title="CSS3">
</p>

<h3 align="center">Systems &amp; tools</h3>

<p align="center">
  <img src="./icons/Linux-Dark.svg" width="42" height="42" alt="Linux" title="Linux">&nbsp;
  <img src="./icons/Windows-Dark.svg" width="42" height="42" alt="Windows" title="Windows">&nbsp;
  <img src="./icons/Bash-Dark.svg" width="42" height="42" alt="Bash" title="Bash">&nbsp;
  <img src="./icons/Git.svg" width="42" height="42" alt="Git" title="Git">&nbsp;
  <img src="./icons/MongoDB.svg" width="42" height="42" alt="MongoDB" title="MongoDB">&nbsp;
  <img src="./icons/VSCode-Dark.svg" width="42" height="42" alt="Visual Studio Code" title="Visual Studio Code">
</p>

### In my lab

I’m setting up a local package mirror on **Ubuntu Server**. I like following a request from the first DNS query in **Wireshark** to the matching entry in the web server’s access log.

<details>
<summary><strong>A packet puzzle</strong> &nbsp;·&nbsp; Does a TCP handshake prove a download worked?</summary>

Imagine the capture ends here.

```text
client  →  mirror    SYN
client  ←  mirror    SYN, ACK
client  →  mirror    ACK
```

**No.** These packets show the TCP handshake. To check the download, I’d check the HTTP status in the server log and compare the bytes sent with the size of the file the client received.

</details>

<!-- Icons from https://github.com/tandpfun/skill-icons at 7f7e691e71aec64e8354bf697835e009d1ad80f8. See icons/LICENSE. -->
