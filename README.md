## Run Locally

**Prerequisites:**  Node.js

apt install -y pipx |
pipx ensurepath |
pipx install impacket |

diretorio de execução dos psexec (/root/.local/bin/psexec.py -h) |
maquinas win com liberação (reg add HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System /v LocalAccountTokenFilterPolicy /t REG_DWORD /d 1 /f) |

1. Install dependencies:|
   `npm install` |
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key |
3. Run the app: | 
   `npm run dev` |
   mp2 install (opicional) 
