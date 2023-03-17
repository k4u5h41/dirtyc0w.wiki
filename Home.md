Welcome to the dirtyc0w wiki!

<h2>Table of PoCs</h2>
<p><strong>Note</strong>: if you experience crashes or locks take a look at <a href="https://github.com/dirtycow/dirtycow.github.io/issues/25#issuecomment-255852675">this</a> fix.</p>


Link | Usage | Description | Family
-- | -- | -- | --
dirtyc0w.c | ./dirtyc0w file content | Read-only write | /proc/self/mem
cowroot.c | ./cowroot | SUID-based root | /proc/self/mem
dirtycow-mem.c | ./dirtycow-mem | libc-based root | /proc/self/mem
pokemon.c | ./d file content | Read-only write | PTRACE_POKEDATA
dirtycow.cr | dirtycow --target --string --offset | Read-only write | /proc/self/mem
dirtyc0w.c | ./dirtycow file content | Read-only write (Android) | /proc/self/mem
dirtycow.rb | use exploit/linux/local/dirtycow and run | SUID-based root | /proc/self/mem
0xdeadbeef.c | ./0xdeadbeef | vDSO-based root | PTRACE_POKEDATA
naughtyc0w.c | ./c0w suid | SUID-based root | /proc/self/mem
c0w.c | ./c0w | SUID-based root | PTRACE_POKEDATA
dirty_pass[...].c | ./dirty_passwd_adjust_cow | /etc/passwd based root | /proc/self/mem
mucow.c | ./mucow destination < payload.exe | Read-only write (multi page) | PTRACE_POKEDATA
cowpy.c | r2pm -i dirtycow | Read-only write (radare2) | /proc/self/mem
dirtycow.fasm | ./main | SUID-based root | /proc/self/mem
dcow.cpp | ./dcow | /etc/passwd based root | /proc/self/mem
dirtyc0w.go | go run dirtyc0w.go -f=file -c=content | Read-only write | /proc/self/mem
dirty.c | ./dirty | /etc/passwd based root | PTRACE_POKEDATA


<h2><a id="user-content-list-of-pocs" class="anchor" aria-hidden="true" href="https://github.com/dirtycow/dirtycow.github.io/wiki/PoCs#list-of-pocs"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2>List of PoCs</h2>
<ul>
<li>
<a href="https://github.com/dirtycow/dirtycow.github.io/blob/master/dirtyc0w.c">https://github.com/dirtycow/dirtycow.github.io/blob/master/dirtyc0w.c</a>
<ul>
<li>Allows user to write on files meant to be read only.</li>
</ul>
</li>
<li>
<a href="https://gist.github.com/rverton/e9d4ff65d703a9084e85fa9df083c679">https://gist.github.com/rverton/e9d4ff65d703a9084e85fa9df083c679</a>
<ul>
<li>Gives the user root by overwriting <code>/usr/bin/passwd</code> or a suid binary.</li>
</ul>
</li>
<li>
<a href="https://gist.github.com/scumjr/17d91f20f73157c722ba2aea702985d2">https://gist.github.com/scumjr/17d91f20f73157c722ba2aea702985d2</a>
<ul>
<li>Gives the user root by patching libc's getuid call and invoking <code>su</code>.</li>
</ul>
</li>
<li>
<a href="https://github.com/dirtycow/dirtycow.github.io/blob/master/pokemon.c">https://github.com/dirtycow/dirtycow.github.io/blob/master/pokemon.c</a>
<ul>
<li>Allows user to write on files meant to be read only.</li>
</ul>
</li>
<li>
<a href="https://github.com/xlucas/dirtycow.cr">https://github.com/xlucas/dirtycow.cr</a>
<ul>
<li>Allows a user to write on files meant to be read only.</li>
</ul>
</li>
<li>
<a href="https://github.com/timwr/CVE-2016-5195">https://github.com/timwr/CVE-2016-5195</a>
<ul>
<li>Allows user to write on files meant to be read only (android).</li>
</ul>
</li>
<li>
<a href="https://github.com/rapid7/metasploit-framework/pull/7476">https://github.com/rapid7/metasploit-framework/pull/7476</a>
<ul>
<li>Metasploit module based on the <code>cowroot</code> PoC.</li>
</ul>
</li>
<li>
<a href="https://github.com/scumjr/dirtycow-vdso">https://github.com/scumjr/dirtycow-vdso</a>
<ul>
<li>Gives the user root by patching the vDSO escapes containers/SELinux doesn't need suid.</li>
</ul>
</li>
<li>
<a href="https://gist.github.com/mak/c36136ccdbebf5ecfefd80c0f2ed6747">https://gist.github.com/mak/c36136ccdbebf5ecfefd80c0f2ed6747</a>
<ul>
<li>Gives the user root by injecting shellcode into a SUID file.</li>
</ul>
</li>
<li>
<a href="https://gist.github.com/KrE80r/42f8629577db95782d5e4f609f437a54">https://gist.github.com/KrE80r/42f8629577db95782d5e4f609f437a54</a>
<ul>
<li>Gives the user root by injecting shellcode into a SUID file using PTRACE_POKEDATA .</li>
</ul>
</li>
<li>
<a href="https://gist.github.com/ngaro/05e084ca638340723b309cd304be77b2">https://gist.github.com/ngaro/05e084ca638340723b309cd304be77b2</a>
<ul>
<li>Gives the user root by replacing /etc/passwd</li>
</ul>
</li>
<li>
<a href="https://gist.github.com/chriscz/f1aca56cf15cfb7793db0141c15718cd">https://gist.github.com/chriscz/f1aca56cf15cfb7793db0141c15718cd</a>
<ul>
<li>Allows user to write on files meant to be read only. Supports writing to multiple pages, not just the first</li>
</ul>
</li>
<li>
<a href="https://github.com/nowsecure/dirtycow">https://github.com/nowsecure/dirtycow</a>
<ul>
<li>Allows the user to write on files meant to be read only, implemented as a radare2 IO plugin.</li>
</ul>
</li>
<li>
<a href="https://github.com/sivizius/dirtycow.fasm">https://github.com/sivizius/dirtycow.fasm</a>
<ul>
<li>Gives the user root by injecting shellcode into a SUID file. implemented for amd64 in flatassembly.</li>
</ul>
</li>
<li>
<a href="https://github.com/gbonacini/CVE-2016-5195">https://github.com/gbonacini/CVE-2016-5195</a>
<ul>
<li>Gives the user root by replacing /etc/passwd</li>
</ul>
</li>
<li>
<a href="https://github.com/mengzhuo/dirty-cow-golang/blob/master/dirtyc0w.go">https://github.com/mengzhuo/dirty-cow-golang/blob/master/dirtyc0w.go</a>
<ul>
<li>Allows user to write on files meant to be read only. implemented for arm32/x86/amd64 in Golang faster than c implement.</li>
</ul>
</li>
<li>
<a href="https://github.com/FireFart/dirtycow/blob/master/dirty.c">https://github.com/FireFart/dirtycow/blob/master/dirty.c</a>
<ul>
<li>Generates a new password hash on the fly and modifies /etc/passwd automatically. Just run and pwn.</li>
</ul>
</li>
</ul>Table of PoCs

