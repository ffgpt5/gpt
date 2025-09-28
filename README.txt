
Gotowe repo-kopiuj-wklej (GitHub Pages):

1) Skopiuj cały folder: /mnt/data/repo_kodi_ready → do swojego repo na GitHub (root).
   Wewnątrz masz:
   - addons.xml
   - addons.xml.md5
   - zips/
     - (Twoje dwa dodatki skopiowane i poprawnie nazwane)
     - repository.ffgpt5/repository.ffgpt5-1.0.0-userpages.zip
     - repository.ffgpt5/repository.ffgpt5-1.0.0-projectpages.zip

2) Włącz GitHub Pages w ustawieniach repo (Settings → Pages → Source: branch main).
3) W Kodi zainstaluj ZIP repo:
   - jeśli używasz stron użytkownika (user pages): /mnt/data/repo_kodi_ready/zips/repository.ffgpt5/repository.ffgpt5-1.0.0-userpages.zip
   - jeśli używasz stron projektu (np. repozytorium o nazwie FFgpt5): /mnt/data/repo_kodi_ready/zips/repository.ffgpt5/repository.ffgpt5-1.0.0-projectpages.zip

4) Po **każdej aktualizacji**:
   - wrzuć nowy ZIP dodatku z większą 'version' do 'zips/<id>/'
   - zregeneruj addons.xml oraz addons.xml.md5 (tu już wygenerowane, ale musisz je ponowić po zmianach).

Wykryte dodatki w Twoich ZIP-ach:
[
  {
    "source": "PTW gpt.zip",
    "addon_id": "script.module.ptw",
    "version": "2025.08.17",
    "name": "PTW Module",
    "provider": "PTW(gpt)",
    "addon_xml_path_in_zip": "script.module.ptw/addon.xml",
    "repo_relpath": "zips/script.module.ptw/script.module.ptw-2025.08.17.zip"
  },
  {
    "source": "FF gpt.zip",
    "error": "not well-formed (invalid token): line 48, column 81"
  }
]
