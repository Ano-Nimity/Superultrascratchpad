❯ echo "unittest exit: $?"
unittest exit: 1

library-ai on  main is 📦 v0.2.2 via 🐍 v3.15.2
❯ libstats
Statistics: counting documents and index chunks...
echo "lStatistics: summarizing failures and media metadata...
Library index statistics

Overview
- Documents: 60,026
- Search chunks: 188,179 full-text; 188,179 vectors
- Latest indexed record: 2026-11-22 13:02:08
- Database size: 1.9 GiB
- Embedding identity: nomic-embed-text:0a109f422b47e3a30ba2b10eca18548e944e8a23073ee3f3e947efcf3c45e59f
- Documents with stale/missing embedding identity: 0

Documents by source and achieved mode
- backups / content: 6,892
- backups / filename: 29,942
- calibre / content: 904
- calibre / metadata: 8
- library / content: 71
- library / filename: 4,238
- music / content: 341
- music / metadata: 2,095
- photos / content: 9,802
- photos / filename: 60
- photos / metadata: 4,022
- shared / filename: 41
- videos / content: 404
- videos / filename: 868
- videos / metadata: 338

Index quality
- Requested content, achieved metadata: 8
- Fallback reasons: extraction error (8)
- Excluded paths: 0
- Persistent failures: 148
  - backups / extraction: 68
  - calibre / extraction: 62
  - library / extraction: 3
  - photos / extraction: 6
  - videos / extraction: 9

Formats
- jpg (12,364), png (5,950), zip (3,568), [unknown] (2,977), heic (2,841), mov (2,647), svg (2,581), eps (2,456), dxf (2,441), bin (2,014), ini (1,880), txt (1,364), other (16,943)

Video technical metadata
- Metadata records: 3,741
- By source: photos (2,131), videos (1,610)
- Total duration represented: 24d 10h 45m 36s
- Total file size represented: 1.4 TiB
- Video codecs: h264 (1,389), hevc (1,032), png (43), mjpeg (32), mpeg4 (22), msmpeg4v3 (2), other (3)
- Audio codecs: pcm_s16le (1,234), aac (1,004), ac3 (121), eac3 (93), dts (36), mp3 (15), other (24)
- Resolutions: 1920x1080 (747), 1920x1440 (663), 1440x1080 (521), 720x1280 (59), 3840x2160 (55), 1280x960 (42), other (436)

Music metadata
- Metadata records: 2,436
- Total duration represented: 7d 4h 50m
- With artist: 1,128/2,436
- With album: 630/2,436
- With title: 1,170/2,436
- With date: 568/2,436
- With genre: 683/2,436

Photo metadata
- Image metadata records: 11,753
- With camera make/model: 8,614/11,753
- With capture date: 9,456/11,753
- With GPS coordinates: 4,022/11,753
- With image dimensions: 11,693/11,753
- With keywords/description: 2,064/11,753

library-ai on  main is 📦 v0.2.2 via 🐍 v3.15.2 took 5s
❯ echo "libstats exit: $?"
libstats exit: 0

library-ai on  main is 📦 v0.2.2 via 🐍 v3.15.2
❯ sqlite3 index/library.db 'PRAGMA user_version;'
╭──────────────╮
│ user_version │
╞══════════════╡
│            2 │
╰──────────────╯

library-ai on  main is 📦 v0.2.2 via 🐍 v3.15.2
❯ libdoctor --quick
Doctor: checking database locks...
Doctor: opening the database read-only...
Doctor: checking schema...
Doctor: running bounded full-text smoke test...
Doctor: checking NAS, Ollama, and AnythingLLM runtime...
{
  "checks": {
    "bounded_fts_smoke": {
      "count": 0,
      "detail": "query completed",
      "ok": true
    },
    "database_locks": {
      "count": 0,
      "detail": {
        "feedback": {
          "database": "/Users/player_one/Projects/library-ai/index/search-feedback.db",
          "exists": true,
          "holders": [],
          "impacts": [],
          "locked": false,
          "stale_metadata": []
        },
        "library": {
          "database": "/Users/player_one/Projects/library-ai/index/library.db",
          "exists": true,
          "holders": [],
          "impacts": [],
          "locked": false,
          "stale_metadata": [
            {
              "command": null,
              "metadata": "pid=17702 command=src/index_cli.py scan /Volumes/ai-index/shared --source shared --mode filename",
              "path": "/Users/player_one/Projects/library-ai/index/library.db.write.lock",
              "pid": 17702,
              "reason": "lock is free but owner metadata remains",
              "role": "application_writer",
              "running": false
            }
          ]
        }
      },
      "ok": true
    },
    "embedding_identity": {
      "count": 0,
      "detail": {
        "identity": "nomic-embed-text:0a109f422b47e3a30ba2b10eca18548e944e8a23073ee3f3e947efcf3c45e59f",
        "metadata_rows": 1,
        "stale_documents": 0,
        "stale_scan": "skipped"
      },
      "ok": true
    },
    "expected_mcp_servers": {
      "count": 0,
      "detail": {
        "config": "/Users/player_one/Library/Application Support/anythingllm-desktop/storage/plugins/anythingllm_mcp_servers.json",
        "missing": []
      },
      "ok": true
    },
    "indexed_documents": {
      "count": 0,
      "detail": {
        "count": 60026,
        "minimum": 1
      },
      "ok": true
    },
    "indexed_source_counts": {
      "count": 0,
      "detail": {
        "counts": {
          "backups": 36834,
          "calibre": 912,
          "library": 4309,
          "music": 2436,
          "photos": 13884,
          "shared": 41,
          "videos": 1610
        },
        "expected": [],
        "missing": []
      },
      "ok": true
    },
    "mount_state": {
      "count": 6,
      "detail": [
        "/Volumes/ai-index/library",
        "/Volumes/ai-index/videos",
        "/Volumes/ai-index/photos",
        "/Volumes/ai-index/music",
        "/Volumes/ai-index/backups",
        "/Volumes/ai-index/shared"
      ],
      "ok": false
    },
    "ollama_embedding_model": {
      "count": 0,
      "detail": {
        "indexed": "nomic-embed-text:0a109f422b47e3a30ba2b10eca18548e944e8a23073ee3f3e947efcf3c45e59f",
        "running": "nomic-embed-text:0a109f422b47e3a30ba2b10eca18548e944e8a23073ee3f3e947efcf3c45e59f"
      },
      "ok": true
    },
    "quick_check": {
      "count": 0,
      "detail": "skipped in quick mode; run without --quick for a full scan",
      "ok": true
    },
    "required_document_columns": {
      "count": 0,
      "detail": "present",
      "ok": true
    },
    "required_schema": {
      "count": 0,
      "detail": "present",
      "ok": true
    },
    "required_vector_columns": {
      "count": 0,
      "detail": "present",
      "ok": true
    },
    "scan_freshness": {
      "count": 1,
      "detail": {
        "age_hours": null,
        "latest_success_utc": null,
        "maximum_age_hours": 192.0,
        "missing_full_scan_sources": [
          "music"
        ],
        "per_source_full_scan_utc": {
          "backups": "2026-11-22T07:15:27.937453+00:00",
          "library": "2026-11-22T07:02:03.683431+00:00",
          "photos": "2026-11-22T07:07:38.665462+00:00",
          "shared": "2026-11-22T18:02:08.737544+00:00",
          "videos": "2026-11-22T07:02:12.885372+00:00"
        }
      },
      "ok": false
    },
    "schema_version": {
      "count": 0,
      "detail": {
        "expected": 2,
        "installed": 2
      },
      "ok": true
    },
    "unfinished_scan_runs": {
      "count": 0,
      "detail": {
        "count": 0
      },
      "ok": true
    },
    "unresolved_scan_failures": {
      "count": 148,
      "detail": {
        "count": 148
      },
      "ok": false
    }
  },
  "database": "/Users/player_one/Projects/library-ai/index/library.db",
  "issues": [
    "unresolved_scan_failures: {'count': 148}",
    "mount_state: ['/Volumes/ai-index/library', '/Volumes/ai-index/videos', '/Volumes/ai-index/photos', '/Volumes/ai-index/music', '/Volumes/ai-index/backups', '/Volumes/ai-index/shared']",
    "scan_freshness: {'latest_success_utc': None, 'age_hours': None, 'maximum_age_hours': 192.0, 'per_source_full_scan_utc': {'backups': '2026-11-22T07:15:27.937453+00:00', 'library': '2026-11-22T07:02:03.683431+00:00', 'photos': '2026-11-22T07:07:38.665462+00:00', 'shared': '2026-11-22T18:02:08.737544+00:00', 'videos': '2026-11-22T07:02:12.885372+00:00'}, 'missing_full_scan_sources': ['music']}"
  ],
  "mode": "quick",
  "ok": false
}

library-ai on  main is 📦 v0.2.2 via 🐍 v3.15.2
❯ libscan /Volumes/ai-index/music --source music --mode filename
ERROR: /Volumes/ai-index/music is not mounted; refusing to scan.

library-ai on  main is 📦 v0.2.2 via 🐍 v3.15.2
❯ nas-up
Password:
Sorry, try again.
Password:
shared: mounted read/write (owner: player_one)
library: mounted read-only (owner: player_one)
videos: mounted read-only (owner: player_one)
photos: mounted read-only (owner: player_one)
music: mounted read-only (owner: player_one)
backups: mounted read-only (owner: player_one)
rm: /Volumes/ai-index/shared/.library-ai-rwtest-4063: Permission denied
CRITICAL: shared is NOT writable — check ai-index permissions on the NAS
library: read-only access verified
videos: read-only access verified
photos: read-only access verified
music: read-only access verified
backups: read-only access verified
Mount check complete WITH FAILURES.

library-ai on  main is 📦 v0.2.2 via 🐍 v3.15.2 took 12s
❯ libscan /Volumes/ai-index/music --source music --mode filename
Discovering files under /Volumes/ai-index/music (source=music, mode=filename)
Discovery progress: 1,397 files in 359 directories; elapsed 10s; current: /Volumes/ai-index/music/iTunes/Queen/Greatest Hits - We Will Rock You Edition
Discovery progress: 1,881 files in 771 directories; elapsed 20s; current: /Volumes/ai-index/music/iTunes/Album Artwork/Cache/1356B936C9496932/13/01
Scanning 2717 item(s) under /Volumes/ai-index/music (source=music, mode=filename)
Scan progress: item 555/2,717; hashed 0 B; elapsed 0s; current: /Volumes/ai-index/music/Ringtones/Recycle Bin - Shortcut.lnk
Scan progress: item 780/2,717; hashed 0 B; elapsed 10s; current: /Volumes/ai-index/music/iTunes/iTunes Media/Mobile Applications/Spartan Hero 1.11.ipa
Scan progress: item 838/2,717; hashed 0 B; elapsed 20s; current: /Volumes/ai-index/music/iTunes/iTunes Media/Mobile Applications/MixADot 2.0.ipa
Scan progress: item 1,886/2,717; hashed 0 B; elapsed 30s; current: /Volumes/ai-index/music/iTunes/Album Artwork/Cache/1356B936C9496932/12/12/03/1356B936C9496932-FECE33067CF853CC.itc
Scan progress: item 1,939/2,717; hashed 0 B; elapsed 40s; current: /Volumes/ai-index/music/iTunes/Album Artwork/Cache/1356B936C9496932/06/03/12/1356B936C9496932-9D164447EDCE1C36.itc
Scan progress: item 1,992/2,717; hashed 0 B; elapsed 50s; current: /Volumes/ai-index/music/iTunes/Album Artwork/Cache/1356B936C9496932/00/05/04/1356B936C9496932-11149DEB7454A450.itc2
Scan progress: item 2,717/2,717; hashed 0 B; elapsed 51s; current: /Volumes/ai-index/music/colby_pixel/thor ragnarok theme song.m4a
Done: 281 added, 0 updated, 2436 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 9 excluded, 0 new failure(s).Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpvysn5rr2/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpvysn5rr2/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpvysn5rr2/files/note.txt
Scan progress: item 1/1; hashed 15 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpvysn5rr2/files/note.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Embedding identity changed; building shadow generation 0/1.
Re-embedded 1/1 vector(s)...
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpvysn5rr2/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpvysn5rr2/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpvysn5rr2/files/note.txt
Scan progress: item 1/1; hashed 15 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpvysn5rr2/files/note.txt
Done: 0 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Excluded exact path and all descendants: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8nhz7kf_/files/book
Purged 0 indexed document(s) and 0 failure record(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8nhz7kf_/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8nhz7kf_/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8nhz7kf_/files/book-old/visible.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8nhz7kf_/files/book-old/visible.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 1 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsoxzcx8l/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsoxzcx8l/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsoxzcx8l/files/private/secret.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsoxzcx8l/files/private/secret.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Excluded exact path and all descendants: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsoxzcx8l/files/private
Purged 1 indexed document(s) and 1 failure record(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp04xmtxy4/files (source=photos, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp04xmtxy4/files (source=photos, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp04xmtxy4/files/sign.jpg
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp04xmtxy4/files/sign.jpg
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpq4_e8zvt/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpq4_e8zvt/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpq4_e8zvt/files/Author/Book/Book.epub
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpq4_e8zvt/files/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpq4_e8zvt/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpq4_e8zvt/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpq4_e8zvt/files/Author/Book/Book.pdf
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpq4_e8zvt/files/Author/Book/Book.pdf
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 1 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphg5tngt6/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphg5tngt6/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphg5tngt6/files/tax-2024.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphg5tngt6/files/tax-2024.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphg5tngt6/files (source=library, mode=filename)
Scanning 2 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphg5tngt6/files (source=library, mode=filename)
Scan progress: item 1/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphg5tngt6/files/tax-2024.txt
Scan progress: item 2/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphg5tngt6/files/tax-2025.txt
Done: 1 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjouvtycr/files/calibrelibrary1 (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjouvtycr/files/calibrelibrary1 (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjouvtycr/files/calibrelibrary1/Author/Book/Book.epub
  FAILED /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjouvtycr/files/calibrelibrary1/Author/Book/Book.epub: broken epub
Scan progress: item 1/1; hashed 13 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjouvtycr/files/calibrelibrary1/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 1 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjouvtycr/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjouvtycr/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjouvtycr/files/calibrelibrary1/Author/Book/Book.epub
Done: 0 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxz23on4x/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxz23on4x/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxz23on4x/files/Author/Book/Book.epub
  FAILED /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxz23on4x/files/Author/Book/Book.epub: broken epub
Scan progress: item 1/1; hashed 13 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxz23on4x/files/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 1 new failure(s).
Retrying /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxz23on4x/files/Author/Book/Book.epub (source=calibre, mode=content)
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxz23on4x/files/Author/Book (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxz23on4x/files/Author/Book (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxz23on4x/files/Author/Book/Book.epub
Scan progress: item 1/1; hashed 6 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxz23on4x/files/Author/Book/Book.epub
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Retry succeeded; persistent record cleared for /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxz23on4x/files/Author/Book/Book.epub.
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmprz9cj3ia/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmprz9cj3ia/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmprz9cj3ia/files/Author/Book/Book.epub
  FAILED /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmprz9cj3ia/files/Author/Book/Book.epub: broken
Scan progress: item 1/1; hashed 6 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmprz9cj3ia/files/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 1 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmprz9cj3ia/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmprz9cj3ia/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmprz9cj3ia/files/Author/Book/Book.epub
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmprz9cj3ia/files/Author/Book/Book.epub
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 1 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp85oc6wrb/files (source=backups, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp85oc6wrb/files (source=backups, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp85oc6wrb/files/backups/library-ai/README.md
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp85oc6wrb/files/backups/library-ai/README.md
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpk_sk7wwz/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpk_sk7wwz/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpk_sk7wwz/files/scan.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpk_sk7wwz/files/scan.pdf
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpk_sk7wwz/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpk_sk7wwz/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpk_sk7wwz/files/scan.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpk_sk7wwz/files/scan.pdf
Done: 0 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpyiaic25u/files (source=photos, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpyiaic25u/files (source=photos, mode=content)
OCR-capable files found, but this is a non-interactive scan; OCR is skipped unless --ocr is supplied.
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpyiaic25u/files/sign.jpg
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpyiaic25u/files/sign.jpg
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 1 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpmwnrpe1a/files (source=photos, mode=content)
Scanning 2 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpmwnrpe1a/files (source=photos, mode=content)
This scan contains OCR-capable PDFs or images. Enable local OCR for this scan? [y/N] OCR enabled for this scan.
Scan progress: item 1/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpmwnrpe1a/files/second.png
Scan progress: item 2/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpmwnrpe1a/files/first.jpg
Done: 2 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsu4x46ad/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsu4x46ad/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsu4x46ad/files/scan.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsu4x46ad/files/scan.pdf
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsu4x46ad/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsu4x46ad/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsu4x46ad/files/scan.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsu4x46ad/files/scan.pdf
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsu4x46ad/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsu4x46ad/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsu4x46ad/files/scan.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsu4x46ad/files/scan.pdf
Done: 0 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsu4x46ad/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsu4x46ad/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsu4x46ad/files/scan.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsu4x46ad/files/scan.pdf
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpw8xnlfh0/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpw8xnlfh0/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpw8xnlfh0/files/large.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpw8xnlfh0/files/large.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 1 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd41fmwup/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd41fmwup/files (source=calibre, mode=content)
This scan contains OCR-capable PDFs or images. Enable local OCR for this scan? [y/N] y
OCR enabled for this scan.
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd41fmwup/files/Author/Book/Book.epub
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd41fmwup/files/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 1 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpfnv5rsp6/files (source=photos, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpfnv5rsp6/files (source=photos, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpfnv5rsp6/files/large.jpg
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpfnv5rsp6/files/large.jpg
Done: 1 added, 0 updated, 0 skipped/unchanged, 1 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpcfmsrfd8/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpcfmsrfd8/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpcfmsrfd8/files/Author/Book/Book.epub
  FAILED /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpcfmsrfd8/files/Author/Book/Book.epub: broken epub
Scan progress: item 1/1; hashed 11 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpcfmsrfd8/files/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 1 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpcfmsrfd8/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpcfmsrfd8/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpcfmsrfd8/files/Author/Book/Book.epub
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpcfmsrfd8/files/Author/Book/Book.epub
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 1 persistent failure(s) skipped, 1 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphwjs6yih/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphwjs6yih/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphwjs6yih/files/gone.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphwjs6yih/files/gone.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphwjs6yih/files (source=library, mode=filename)
WARNING: 0 candidate files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphwjs6yih/files. Likely causes:
 1. share not mounted (check the configured NAS root: /Volumes/ai-index)
 2. --ext filter or exclusion list excluded everything
 3. directory is genuinely empty
Scanning 0 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphwjs6yih/files (source=library, mode=filename)
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphwjs6yih/files (source=library, mode=filename)
WARNING: 0 candidate files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphwjs6yih/files. Likely causes:
 1. share not mounted (check the configured NAS root: /Volumes/ai-index)
 2. --ext filter or exclusion list excluded everything
 3. directory is genuinely empty
Scanning 0 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphwjs6yih/files (source=library, mode=filename)
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Would remove 1 stale document(s) and 0 stale failure record(s):
  document: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphwjs6yih/files/gone.txt
Dry run only. Re-run with --apply after reviewing these paths.
Removing 1 stale document(s) and 0 stale failure record(s):
  document: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphwjs6yih/files/gone.txt
Prune applied. Rollback database: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphwjs6yih/prune-rollbacks/library-20261123-101913-3803.db
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpo66v5rf5/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpo66v5rf5/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpo66v5rf5/files/unreadable.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpo66v5rf5/files/unreadable.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpvushs461/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpvushs461/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpvushs461/files/scan.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpvushs461/files/scan.pdf
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpvushs461/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpvushs461/files (source=library, mode=content)
This scan contains OCR-capable PDFs or images. Enable local OCR for this scan? [y/N] OCR enabled for this scan.
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpvushs461/files/scan.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpvushs461/files/scan.pdf
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpbjh8rh_r/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpbjh8rh_r/files (source=calibre, mode=content)
This scan contains OCR-capable PDFs or images. Enable local OCR for this scan? [y/N] y
OCR enabled for this scan.
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpbjh8rh_r/files/Author/Book/Book.epub
Scan progress: item 1/1; hashed 7 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpbjh8rh_r/files/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Retrying /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpbjh8rh_r/files/Author/Book/Book.pdf (source=calibre, mode=content)
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpbjh8rh_r/files/Author/Book (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpbjh8rh_r/files/Author/Book (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpbjh8rh_r/files/Author/Book/Book.pdf
Scan progress: item 1/1; hashed 8 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpbjh8rh_r/files/Author/Book/Book.epub
Done: 0 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Retry succeeded; persistent record cleared for /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpbjh8rh_r/files/Author/Book/Book.pdf.
Search: finding full-text matches...
Search: embedding query...
Search: scoring 1 semantic vector(s)...
Search: scored 1/1 semantic vectors.
Search: done in 0.0s.
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp57dua6tv/files (source=library, mode=filename)
WARNING: 0 candidate files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp57dua6tv/files. Likely causes:
 1. share not mounted (check the configured NAS root: /Volumes/ai-index)
 2. --ext filter or exclusion list excluded everything
 3. directory is genuinely empty
Scanning 0 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp57dua6tv/files (source=library, mode=filename)
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 2 excluded, 0 new failure(s).
Embedding identity changed; building shadow generation 0/257.
Re-embedded 256/257 vector(s)...Embedding identity changed; building shadow generation 256/257.
Re-embedded 257/257 vector(s)...
Embedding identity changed; building shadow generation 0/257.
Re-embedded 257/257 vector(s)...
Active generation 1: missing=0, orphan=0, malformed=0, mixed_dimensions=1, stale_hashes=1
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpo3ok8lke/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpo3ok8lke/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpo3ok8lke/files/scan.pdf
Scan progress: item 1/1; hashed 9 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpo3ok8lke/files/scan.pdf
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpo3ok8lke/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpo3ok8lke/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpo3ok8lke/files/scan.pdf
Scan progress: item 1/1; hashed 9 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpo3ok8lke/files/scan.pdf
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphfvzcfe8/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphfvzcfe8/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphfvzcfe8/files/note.txt
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphfvzcfe8/files/note.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphfvzcfe8/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphfvzcfe8/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphfvzcfe8/files/note.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphfvzcfe8/files/note.txt
Done: 0 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp6mi4bxu5/files (source=library, mode=content)
Scanning 2 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp6mi4bxu5/files (source=library, mode=content)
Scan progress: item 1/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp6mi4bxu5/files/unreadable.txt
Scan progress: item 2/2; hashed 17 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp6mi4bxu5/files/missing.txt
Done: 2 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp6mi4bxu5/files (source=library, mode=content)
NOTE: 1 unreadable directories skipped (e.g. /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp6mi4bxu5/files/unreadable.txt: denied) — normal for #recycle or admin-only folders
WARNING: 0 candidate files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp6mi4bxu5/files. Likely causes:
 1. share not mounted (check the configured NAS root: /Volumes/ai-index)
 2. --ext filter or exclusion list excluded everything
 3. directory is genuinely empty
Scanning 0 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp6mi4bxu5/files (source=library, mode=content)
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_roi1oj/files (source=library, mode=content)
Scanning 2 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_roi1oj/files (source=library, mode=content)
Scan progress: item 1/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_roi1oj/files/first.txt
Scan progress: item 2/2; hashed 11 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_roi1oj/files/second.txt
Done: 2 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Embedding identity changed; building shadow generation 0/2.
Re-embedded 2/2 vector(s)...
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_roi1oj/files (source=library, mode=content)
Scanning 2 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_roi1oj/files (source=library, mode=content)
Scan progress: item 1/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_roi1oj/files/first.txt
Scan progress: item 2/2; hashed 11 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_roi1oj/files/second.txt
Done: 0 added, 0 updated, 2 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_roi1oj/files (source=library, mode=content)
Scanning 2 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_roi1oj/files (source=library, mode=content)
Scan progress: item 1/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_roi1oj/files/first.txt
Scan progress: item 2/2; hashed 13 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_roi1oj/files/second.txt
Done: 0 added, 1 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Embedding identity changed; building shadow generation 1/2.
Re-embedded 2/2 vector(s)...
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_roi1oj/files (source=library, mode=content)
Scanning 2 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_roi1oj/files (source=library, mode=content)
Scan progress: item 1/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_roi1oj/files/first.txt
Scan progress: item 2/2; hashed 13 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_roi1oj/files/second.txt
Done: 0 added, 0 updated, 2 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp1yqkhsgh/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp1yqkhsgh/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp1yqkhsgh/files/note.txt
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp1yqkhsgh/files/note.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp1yqkhsgh/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp1yqkhsgh/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp1yqkhsgh/files/note.txt
Done: 0 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_ah_31j/files (source=videos, mode=metadata)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_ah_31j/files (source=videos, mode=metadata)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_ah_31j/files/movie.mp4
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_ah_31j/files/movie.mp4
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_ah_31j/files (source=videos, mode=metadata)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_ah_31j/files (source=videos, mode=metadata)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_ah_31j/files/movie.mp4
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpc_ah_31j/files/movie.mp4
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwclwdwiq/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwclwdwiq/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwclwdwiq/files/note.txt
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwclwdwiq/files/note.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwclwdwiq/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwclwdwiq/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwclwdwiq/files/note.txt
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwclwdwiq/files/note.txt
Done: 0 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwclwdwiq/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwclwdwiq/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwclwdwiq/files/note.txt
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwclwdwiq/files/note.txt
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsm5dwmpr/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsm5dwmpr/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsm5dwmpr/files/visible.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsm5dwmpr/files/visible.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 2 excluded, 0 new failure(s).
Would remove 0 stale document(s) and 0 stale failure record(s):
Dry run only. Re-run with --apply after reviewing these paths.
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpecgeabqm/files (source=library, mode=filename)
Scanning 3 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpecgeabqm/files (source=library, mode=filename)
Scan progress: item 1/3; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpecgeabqm/files/visible.txt
Scan progress: item 3/3; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpecgeabqm/files/.visible-hidden-name.txt
Done: 3 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 3 excluded, 0 new failure(s).
Would remove 0 stale document(s) and 0 stale failure record(s):
Dry run only. Re-run with --apply after reviewing these paths.
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmptg9x00w3/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmptg9x00w3/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmptg9x00w3/files/note.txt
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmptg9x00w3/files/note.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd_ycruex/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd_ycruex/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd_ycruex/files/note.txt
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd_ycruex/files/note.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd_ycruex/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd_ycruex/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd_ycruex/files/note.txt
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd_ycruex/files/note.txt
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd_ycruex/files (source=library, mode=content)
WARNING: 0 candidate files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd_ycruex/files. Likely causes:
 1. share not mounted (check the configured NAS root: /Volumes/ai-index)
 2. --ext filter or exclusion list excluded everything
 3. directory is genuinely empty
Scanning 0 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd_ycruex/files (source=library, mode=content)
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd_ycruex/files (source=library, mode=content)
WARNING: 0 candidate files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd_ycruex/files. Likely causes:
 1. share not mounted (check the configured NAS root: /Volumes/ai-index)
 2. --ext filter or exclusion list excluded everything
 3. directory is genuinely empty
Scanning 0 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd_ycruex/files (source=library, mode=content)
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Removing 1 stale document(s) and 0 stale failure record(s):
  document: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd_ycruex/files/note.txt
Prune applied. Rollback database: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpd_ycruex/prune-rollbacks/library-20261123-101915-3803.db
SKIPPED: another ingestion run holds /var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpkgpfrq_1/scheduled.lock

[1/2] one

[2/2] two
COMMAND FAILED (1): two

Ingestion profile 'test' finished: 1 succeeded, 1 failed.

[1/2] cancelled
COMMAND CANCELLED: cancelled

nightly: test
Ingestion log: /var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpfc07q0r8/logs/ingest-nightly-20261123-101915-860937-3803.log

nightly: test
  1. child
     /Users/player_one/Projects/library-ai/.venv/bin/python -c 'import sys; print('"'"'child out'"'"'); print('"'"'child err'"'"', file=sys.stderr)'
Ingestion log: /var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpasst0cwm/logs/ingest-nightly-20261123-101915-863193-3803.log

nightly: test
Ingestion log: /var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpoy3e6br6/logs/ingest-nightly-20261123-101915-876829-3803.log
Search: finding full-text matches...
Search: embedding query...
Search: done in 0.0s.
Search: finding full-text matches...
Search: embedding query...
Search: done in 0.0s.
Search: finding full-text matches...
Search: embedding query...
Search: done in 0.0s.
Search: finding full-text matches...
Search: embedding query...
Search: done in 0.0s.
Ignoring stale resume state partial.json: unusable resume state: Expecting property name enclosed in double quotes: line 1 column 2 (char 1)
Ignoring stale resume state partial.json: invalid resume object
Book: Bad Citations — unknown author
1 chunks to map...
[1/1] 0.0 min elapsed
Reducing...
Book: Retry Book — unknown author
4-retry.digest.md already exists and is current; retrying indexing.
Indexed existing digest /var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp54zq5mcn/digests/4-retry.digest.md
Book: Example Book — A. Writer
2 chunks to map...
[2/2] 0.0 min elapsed
Reducing...
Wrote and indexed /var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpf5b0n7o8/digests/7-example.digest.md
Ignoring stale resume state partial.json: mismatched document_hash
Ignoring stale resume state partial.json: mismatched chunks_digest
======================================================================
ERROR: test_read_db_reports_legacy_schema_migration (test_index_cli.IndexBehaviorTests.test_read_db_reports_legacy_schema_migration)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/player_one/Projects/library-ai/tests/test_index_cli.py", line 1054, in test_read_db_reports_legacy_schema_migration
    index_cli.read_db()
  File "/Users/player_one/Projects/library-ai/src/index_cli.py", line 527, in read_db
    validate_read_schema(con)
  File "/Users/player_one/Projects/library-ai/src/index_cli.py", line 487, in validate_read_schema
    generation_row = con.execute(
                     ^^^^^^^^^^^^
sqlite3.OperationalError: no such table: index_metadata

======================================================================
FAIL: test_install_merges_managed_entries_and_backs_up_existing_config (test_install_anythingllm_mcp.AnythingLlmMcpInstallerTests.test_install_merges_managed_entries_and_backs_up_existing_config)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/player_one/Projects/library-ai/tests/test_install_anythingllm_mcp.py", line 83, in test_install_merges_managed_entries_and_backs_up_existing_config
    self.assertEqual(
AssertionError: '/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm00[42 chars]thon' != '/private/var/folders/k9/6chb_l7j461_ff6r2w[50 chars]thon'
- /var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp3pckgknj/library-ai/.venv/bin/python
+ /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp3pckgknj/library-ai/.venv/bin/python
? ++++++++


======================================================================
FAIL: test_version_one_additions_bundle_remains_verifiable_and_restorable (test_maintenance.MaintenanceTests.test_version_one_additions_bundle_remains_verifiable_and_restorable)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/player_one/Projects/library-ai/tests/test_maintenance.py", line 351, in test_version_one_additions_bundle_remains_verifiable_and_restorable
    self.assertIn(str(restored), preview["targets"])
AssertionError: '/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_48xypw8/restored-system-prompt.md' not found in ['/private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_48xypw8/legacy-restored.db', '/private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_48xypw8/restored-system-prompt.md', '/private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_48xypw8/legacy-digests']

----------------------------------------------------------------------
Ran 277 tests in 12.374s

FAILED (failures=2, errors=1)
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute

library-ai on  main is 📦 v0.2.2 via 🐍 v3.15.2 took 12s
❯ echo "unittest exit: $?"
unittest exit: 1

library-ai on  main is 📦 v0.2.2 via 🐍 v3.15.2
❯ libstats
Statistics: counting documents and index chunks...
echo "lStatistics: summarizing failures and media metadata...
Library index statistics

Overview
- Documents: 60,026
- Search chunks: 188,179 full-text; 188,179 vectors
- Latest indexed record: 2026-11-22 13:02:08
- Database size: 1.9 GiB
- Embedding identity: nomic-embed-text:0a109f422b47e3a30ba2b10eca18548e944e8a23073ee3f3e947efcf3c45e59f
- Documents with stale/missing embedding identity: 0

Documents by source and achieved mode
- backups / content: 6,892
- backups / filename: 29,942
- calibre / content: 904
- calibre / metadata: 8
- library / content: 71
- library / filename: 4,238
- music / content: 341
- music / metadata: 2,095
- photos / content: 9,802
- photos / filename: 60
- photos / metadata: 4,022
- shared / filename: 41
- videos / content: 404
- videos / filename: 868
- videos / metadata: 338

Index quality
- Requested content, achieved metadata: 8
- Fallback reasons: extraction error (8)
- Excluded paths: 0
- Persistent failures: 148
  - backups / extraction: 68
  - calibre / extraction: 62
  - library / extraction: 3
  - photos / extraction: 6
  - videos / extraction: 9

Formats
- jpg (12,364), png (5,950), zip (3,568), [unknown] (2,977), heic (2,841), mov (2,647), svg (2,581), eps (2,456), dxf (2,441), bin (2,014), ini (1,880), txt (1,364), other (16,943)

Video technical metadata
- Metadata records: 3,741
- By source: photos (2,131), videos (1,610)
- Total duration represented: 24d 10h 45m 36s
- Total file size represented: 1.4 TiB
- Video codecs: h264 (1,389), hevc (1,032), png (43), mjpeg (32), mpeg4 (22), msmpeg4v3 (2), other (3)
- Audio codecs: pcm_s16le (1,234), aac (1,004), ac3 (121), eac3 (93), dts (36), mp3 (15), other (24)
- Resolutions: 1920x1080 (747), 1920x1440 (663), 1440x1080 (521), 720x1280 (59), 3840x2160 (55), 1280x960 (42), other (436)

Music metadata
- Metadata records: 2,436
- Total duration represented: 7d 4h 50m
- With artist: 1,128/2,436
- With album: 630/2,436
- With title: 1,170/2,436
- With date: 568/2,436
- With genre: 683/2,436

Photo metadata
- Image metadata records: 11,753
- With camera make/model: 8,614/11,753
- With capture date: 9,456/11,753
- With GPS coordinates: 4,022/11,753
- With image dimensions: 11,693/11,753
- With keywords/description: 2,064/11,753

library-ai on  main is 📦 v0.2.2 via 🐍 v3.15.2 took 5s
❯ echo "libstats exit: $?"
libstats exit: 0

library-ai on  main is 📦 v0.2.2 via 🐍 v3.15.2
❯  tests.test_library_search \
  tests.test_libsearch_mcp \
  tests.test_maintenance \
  tests.test_grounding_contract \
  tests.test_reliability_scenarios \
  tests.test_search_receipts
```

Then syntax checks:

```sh
.venv/bin/python -m compileall -q src tests
bash -n src/*.sh
```

Runtime smoke tests:

```sh
nas-down
nas-up
libdoctor --quick
```

Run one small filename scan to apply schema version 2 and validate indexing:

```sh
libscan /Volumes/ai-index/shared --source shared --mode filename
```

Test the original failure case with deliberately small pages:

```sh
librequest "what years taxes have I done?" --json --limit 2
```

Confirm:
- It reports the total number of matches.
- `aggregates.scope` is `complete_match_set`.
- All years appear in `explicit_year_tokens`, even though only two files are returned.
- A `snapshot` and `next_offset` are returned.

Use that snapshot for page two:

```sh
librequest "what years taxes have I done?" \
  --json --limit 2 --offset 2 --snapshot SNAPSHOT_FROM_FIRST_PAGE
```

Finally, restart AnythingLLM and test:

```text
@agent What years of taxes do I have?
@agent Show the folder structure under Finances.
@agent Search only my library for tax records.
```

Verify it returns real indexed paths, does not invent files, and states any coverage or truncation limitations.



qwen3:14b-q4_K_M · 2m 6s (10.15 tok/s) · Nov 21, 10:59 PM

❯ .venv/bin/python -m unittest -q \
  tests.test_project_paths \
  tests.test_install_anythingllm_mcp \
  tests.test_shell_commands \
  tests.test_ingest \
  tests.test_index_cli \
  tests.test_index_lifecycle \
  tests.test_library_search \
  tests.test_libsearch_mcp \
  tests.test_maintenance \
  tests.test_grounding_contract \
  tests.test_reliability_scenarios \
  tests.test_search_receipts
SKIPPED: another ingestion run holds /var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpn98pm7dp/scheduled.lock

[1/2] one

[2/2] two
COMMAND FAILED (1): two

Ingestion profile 'test' finished: 1 succeeded, 1 failed.

[1/2] cancelled
COMMAND CANCELLED: cancelled

nightly: test
Ingestion log: /var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpr451qxbe/logs/ingest-nightly-20261122-125605-335991-17265.log

nightly: test
  1. child
     /Users/player_one/Projects/library-ai/.venv/bin/python -c 'import sys; print('"'"'child out'"'"'); print('"'"'child err'"'"', file=sys.stderr)'
Ingestion log: /var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpw5lgozc3/logs/ingest-nightly-20261122-125605-337960-17265.log

nightly: test
Ingestion log: /var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwe4frt58/logs/ingest-nightly-20261122-125605-351059-17265.log
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpnv_0wc03/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpnv_0wc03/files (source=calibre, mode=content)
This scan contains OCR-capable PDFs or images. Enable local OCR for this scan? [y/N] y
OCR enabled for this scan.
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpnv_0wc03/files/Author/Book/Book.epub
  FAILED /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpnv_0wc03/files/Author/Book/Book.epub: cannot extract
  FAILED /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpnv_0wc03/files/Author/Book/Book.pdf: cannot extract
Scan progress: item 1/1; hashed 12 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpnv_0wc03/files/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 2 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp0x_ebxhm/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp0x_ebxhm/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp0x_ebxhm/files/calibrelibrary1/Author/PDF Book/PDF Book.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp0x_ebxhm/files/calibrelibrary1/Author/PDF Book/PDF Book.pdf
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmptv3o7mo3/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmptv3o7mo3/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmptv3o7mo3/files/Author/Book/Book.epub
  FAILED /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmptv3o7mo3/files/Author/Book/Book.epub: broken epub
Scan progress: item 1/1; hashed 13 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmptv3o7mo3/files/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 1 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwubqmql8/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwubqmql8/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwubqmql8/files/removed.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwubqmql8/files/removed.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwubqmql8/files (source=library, mode=filename)
WARNING: 0 candidate files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwubqmql8/files. Likely causes:
 1. share not mounted (check the configured NAS root: /Volumes/ai-index)
 2. --ext filter or exclusion list excluded everything
 3. directory is genuinely empty
Scanning 0 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwubqmql8/files (source=library, mode=filename)
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 1 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwubqmql8/files (source=library, mode=filename)
WARNING: 0 candidate files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwubqmql8/files. Likely causes:
 1. share not mounted (check the configured NAS root: /Volumes/ai-index)
 2. --ext filter or exclusion list excluded everything
 3. directory is genuinely empty
Scanning 0 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwubqmql8/files (source=library, mode=filename)
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 1 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4w739q8k/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4w739q8k/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4w739q8k/files/gone.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4w739q8k/files/gone.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4w739q8k/files (source=library, mode=filename)
WARNING: 0 candidate files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4w739q8k/files. Likely causes:
 1. share not mounted (check the configured NAS root: /Volumes/ai-index)
 2. --ext filter or exclusion list excluded everything
 3. directory is genuinely empty
Scanning 0 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4w739q8k/files (source=library, mode=filename)
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4w739q8k/files (source=library, mode=filename)
WARNING: 0 candidate files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4w739q8k/files. Likely causes:
 1. share not mounted (check the configured NAS root: /Volumes/ai-index)
 2. --ext filter or exclusion list excluded everything
 3. directory is genuinely empty
Scanning 0 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4w739q8k/files (source=library, mode=filename)
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Removing 1 stale document(s) and 0 stale failure record(s):
  document: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4w739q8k/files/gone.txt
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8uvzft82/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8uvzft82/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8uvzft82/files/Author/Book/Book.epub
  FAILED /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8uvzft82/files/Author/Book/Book.epub: broken
Scan progress: item 1/1; hashed 6 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8uvzft82/files/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 1 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8uvzft82/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8uvzft82/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8uvzft82/files/Author/Book/Book.epub
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8uvzft82/files/Author/Book/Book.epub
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 1 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8uvzft82/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8uvzft82/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8uvzft82/files/Author/Book/Book.epub
Retrying changed failed file: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8uvzft82/files/Author/Book/Book.epub
Scan progress: item 1/1; hashed 20 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8uvzft82/files/Author/Book/Book.epub
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwfst5fxc/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwfst5fxc/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwfst5fxc/files/large.txt
Scan progress: item 1/1; hashed 2.0 MiB; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpwfst5fxc/files/large.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8reulnr9/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8reulnr9/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8reulnr9/files/note.txt
Scan progress: item 1/1; hashed 15 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8reulnr9/files/note.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Embedding identity changed; building shadow generation 0/1.
Re-embedded 1/1 vector(s)...
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8reulnr9/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8reulnr9/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8reulnr9/files/note.txt
Scan progress: item 1/1; hashed 15 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp8reulnr9/files/note.txt
Done: 0 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Excluded exact path and all descendants: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpmog_rvrr/files/book
Purged 0 indexed document(s) and 0 failure record(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpmog_rvrr/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpmog_rvrr/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpmog_rvrr/files/book-old/visible.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpmog_rvrr/files/book-old/visible.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 1 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpls0fveau/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpls0fveau/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpls0fveau/files/private/secret.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpls0fveau/files/private/secret.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Excluded exact path and all descendants: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpls0fveau/files/private
Purged 1 indexed document(s) and 1 failure record(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpp7bm0rbz/files (source=photos, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpp7bm0rbz/files (source=photos, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpp7bm0rbz/files/sign.jpg
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpp7bm0rbz/files/sign.jpg
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpf12hvate/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpf12hvate/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpf12hvate/files/Author/Book/Book.epub
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpf12hvate/files/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpf12hvate/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpf12hvate/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpf12hvate/files/Author/Book/Book.pdf
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpf12hvate/files/Author/Book/Book.pdf
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 1 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp6js8g17d/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp6js8g17d/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp6js8g17d/files/tax-2024.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp6js8g17d/files/tax-2024.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp6js8g17d/files (source=library, mode=filename)
Scanning 2 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp6js8g17d/files (source=library, mode=filename)
Scan progress: item 1/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp6js8g17d/files/tax-2024.txt
Scan progress: item 2/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp6js8g17d/files/tax-2025.txt
Done: 1 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp1pl0hzva/files/calibrelibrary1 (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp1pl0hzva/files/calibrelibrary1 (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp1pl0hzva/files/calibrelibrary1/Author/Book/Book.epub
  FAILED /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp1pl0hzva/files/calibrelibrary1/Author/Book/Book.epub: broken epub
Scan progress: item 1/1; hashed 13 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp1pl0hzva/files/calibrelibrary1/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 1 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp1pl0hzva/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp1pl0hzva/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp1pl0hzva/files/calibrelibrary1/Author/Book/Book.epub
Done: 0 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphgax3_6a/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphgax3_6a/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphgax3_6a/files/Author/Book/Book.epub
  FAILED /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphgax3_6a/files/Author/Book/Book.epub: broken epub
Scan progress: item 1/1; hashed 13 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphgax3_6a/files/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 1 new failure(s).
Retrying /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphgax3_6a/files/Author/Book/Book.epub (source=calibre, mode=content)
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphgax3_6a/files/Author/Book (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphgax3_6a/files/Author/Book (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphgax3_6a/files/Author/Book/Book.epub
Scan progress: item 1/1; hashed 6 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphgax3_6a/files/Author/Book/Book.epub
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Retry succeeded; persistent record cleared for /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmphgax3_6a/files/Author/Book/Book.epub.
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpe4k444pi/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpe4k444pi/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpe4k444pi/files/Author/Book/Book.epub
  FAILED /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpe4k444pi/files/Author/Book/Book.epub: broken
Scan progress: item 1/1; hashed 6 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpe4k444pi/files/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 1 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpe4k444pi/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpe4k444pi/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpe4k444pi/files/Author/Book/Book.epub
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpe4k444pi/files/Author/Book/Book.epub
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 1 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpbcmfdoez/files (source=backups, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpbcmfdoez/files (source=backups, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpbcmfdoez/files/backups/library-ai/README.md
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpbcmfdoez/files/backups/library-ai/README.md
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp848o9qlw/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp848o9qlw/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp848o9qlw/files/scan.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp848o9qlw/files/scan.pdf
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp848o9qlw/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp848o9qlw/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp848o9qlw/files/scan.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp848o9qlw/files/scan.pdf
Done: 0 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpt1_p2usw/files (source=photos, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpt1_p2usw/files (source=photos, mode=content)
OCR-capable files found, but this is a non-interactive scan; OCR is skipped unless --ocr is supplied.
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpt1_p2usw/files/sign.jpg
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpt1_p2usw/files/sign.jpg
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 1 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpoz7dvnto/files (source=photos, mode=content)
Scanning 2 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpoz7dvnto/files (source=photos, mode=content)
This scan contains OCR-capable PDFs or images. Enable local OCR for this scan? [y/N] OCR enabled for this scan.
Scan progress: item 1/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpoz7dvnto/files/second.png
Scan progress: item 2/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpoz7dvnto/files/first.jpg
Done: 2 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp45p8momp/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp45p8momp/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp45p8momp/files/scan.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp45p8momp/files/scan.pdf
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp45p8momp/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp45p8momp/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp45p8momp/files/scan.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp45p8momp/files/scan.pdf
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp45p8momp/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp45p8momp/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp45p8momp/files/scan.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp45p8momp/files/scan.pdf
Done: 0 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp45p8momp/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp45p8momp/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp45p8momp/files/scan.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp45p8momp/files/scan.pdf
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpi2ri19fk/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpi2ri19fk/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpi2ri19fk/files/large.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpi2ri19fk/files/large.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 1 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp9nyjdqr0/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp9nyjdqr0/files (source=calibre, mode=content)
This scan contains OCR-capable PDFs or images. Enable local OCR for this scan? [y/N] y
OCR enabled for this scan.
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp9nyjdqr0/files/Author/Book/Book.epub
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp9nyjdqr0/files/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 1 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpyn4erdcr/files (source=photos, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpyn4erdcr/files (source=photos, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpyn4erdcr/files/large.jpg
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpyn4erdcr/files/large.jpg
Done: 1 added, 0 updated, 0 skipped/unchanged, 1 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxx75j4g5/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxx75j4g5/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxx75j4g5/files/Author/Book/Book.epub
  FAILED /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxx75j4g5/files/Author/Book/Book.epub: broken epub
Scan progress: item 1/1; hashed 11 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxx75j4g5/files/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 1 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxx75j4g5/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxx75j4g5/files (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxx75j4g5/files/Author/Book/Book.epub
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxx75j4g5/files/Author/Book/Book.epub
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 1 persistent failure(s) skipped, 1 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_zgfczxj/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_zgfczxj/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_zgfczxj/files/gone.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_zgfczxj/files/gone.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_zgfczxj/files (source=library, mode=filename)
WARNING: 0 candidate files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_zgfczxj/files. Likely causes:
 1. share not mounted (check the configured NAS root: /Volumes/ai-index)
 2. --ext filter or exclusion list excluded everything
 3. directory is genuinely empty
Scanning 0 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_zgfczxj/files (source=library, mode=filename)
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_zgfczxj/files (source=library, mode=filename)
WARNING: 0 candidate files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_zgfczxj/files. Likely causes:
 1. share not mounted (check the configured NAS root: /Volumes/ai-index)
 2. --ext filter or exclusion list excluded everything
 3. directory is genuinely empty
Scanning 0 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_zgfczxj/files (source=library, mode=filename)
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Would remove 1 stale document(s) and 0 stale failure record(s):
  document: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_zgfczxj/files/gone.txt
Dry run only. Re-run with --apply after reviewing these paths.
Removing 1 stale document(s) and 0 stale failure record(s):
  document: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_zgfczxj/files/gone.txt
Prune applied. Rollback database: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_zgfczxj/prune-rollbacks/library-20261122-125618-17265.db
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxcfgq2ug/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxcfgq2ug/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxcfgq2ug/files/unreadable.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpxcfgq2ug/files/unreadable.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp39yqek8s/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp39yqek8s/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp39yqek8s/files/scan.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp39yqek8s/files/scan.pdf
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp39yqek8s/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp39yqek8s/files (source=library, mode=content)
This scan contains OCR-capable PDFs or images. Enable local OCR for this scan? [y/N] OCR enabled for this scan.
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp39yqek8s/files/scan.pdf
Scan progress: item 1/1; hashed 3 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp39yqek8s/files/scan.pdf
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpma2yz8z8/files (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpma2yz8z8/files (source=calibre, mode=content)
This scan contains OCR-capable PDFs or images. Enable local OCR for this scan? [y/N] y
OCR enabled for this scan.
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpma2yz8z8/files/Author/Book/Book.epub
Scan progress: item 1/1; hashed 7 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpma2yz8z8/files/Author/Book/Book.epub
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Retrying /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpma2yz8z8/files/Author/Book/Book.pdf (source=calibre, mode=content)
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpma2yz8z8/files/Author/Book (source=calibre, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpma2yz8z8/files/Author/Book (source=calibre, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpma2yz8z8/files/Author/Book/Book.pdf
Scan progress: item 1/1; hashed 8 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpma2yz8z8/files/Author/Book/Book.epub
Done: 0 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Retry succeeded; persistent record cleared for /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpma2yz8z8/files/Author/Book/Book.pdf.
Search: finding full-text matches...
Search: embedding query...
Search: scoring 1 semantic vector(s)...
Search: scored 1/1 semantic vectors.
Search: done in 0.0s.
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpa1mnqnae/files (source=library, mode=filename)
WARNING: 0 candidate files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpa1mnqnae/files. Likely causes:
 1. share not mounted (check the configured NAS root: /Volumes/ai-index)
 2. --ext filter or exclusion list excluded everything
 3. directory is genuinely empty
Scanning 0 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpa1mnqnae/files (source=library, mode=filename)
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 2 excluded, 0 new failure(s).
Embedding identity changed; building shadow generation 0/257.
Re-embedded 256/257 vector(s)...Embedding identity changed; building shadow generation 256/257.
Re-embedded 257/257 vector(s)...
Embedding identity changed; building shadow generation 0/257.
Re-embedded 257/257 vector(s)...
Active generation 1: missing=0, orphan=0, malformed=0, mixed_dimensions=1, stale_hashes=1
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpw7mnuqif/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpw7mnuqif/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpw7mnuqif/files/scan.pdf
Scan progress: item 1/1; hashed 9 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpw7mnuqif/files/scan.pdf
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpw7mnuqif/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpw7mnuqif/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpw7mnuqif/files/scan.pdf
Scan progress: item 1/1; hashed 9 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpw7mnuqif/files/scan.pdf
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpkaartf_u/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpkaartf_u/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpkaartf_u/files/note.txt
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpkaartf_u/files/note.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpkaartf_u/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpkaartf_u/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpkaartf_u/files/note.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpkaartf_u/files/note.txt
Done: 0 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpq0vx45l5/files (source=library, mode=content)
Scanning 2 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpq0vx45l5/files (source=library, mode=content)
Scan progress: item 1/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpq0vx45l5/files/unreadable.txt
Scan progress: item 2/2; hashed 17 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpq0vx45l5/files/missing.txt
Done: 2 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpq0vx45l5/files (source=library, mode=content)
NOTE: 1 unreadable directories skipped (e.g. /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpq0vx45l5/files/unreadable.txt: denied) — normal for #recycle or admin-only folders
WARNING: 0 candidate files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpq0vx45l5/files. Likely causes:
 1. share not mounted (check the configured NAS root: /Volumes/ai-index)
 2. --ext filter or exclusion list excluded everything
 3. directory is genuinely empty
Scanning 0 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpq0vx45l5/files (source=library, mode=content)
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjzcn5b5f/files (source=library, mode=content)
Scanning 2 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjzcn5b5f/files (source=library, mode=content)
Scan progress: item 1/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjzcn5b5f/files/first.txt
Scan progress: item 2/2; hashed 11 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjzcn5b5f/files/second.txt
Done: 2 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Embedding identity changed; building shadow generation 0/2.
Re-embedded 2/2 vector(s)...
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjzcn5b5f/files (source=library, mode=content)
Scanning 2 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjzcn5b5f/files (source=library, mode=content)
Scan progress: item 1/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjzcn5b5f/files/first.txt
Scan progress: item 2/2; hashed 11 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjzcn5b5f/files/second.txt
Done: 0 added, 0 updated, 2 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjzcn5b5f/files (source=library, mode=content)
Scanning 2 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjzcn5b5f/files (source=library, mode=content)
Scan progress: item 1/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjzcn5b5f/files/first.txt
Scan progress: item 2/2; hashed 13 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjzcn5b5f/files/second.txt
Done: 0 added, 1 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Embedding identity changed; building shadow generation 1/2.
Re-embedded 2/2 vector(s)...
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjzcn5b5f/files (source=library, mode=content)
Scanning 2 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjzcn5b5f/files (source=library, mode=content)
Scan progress: item 1/2; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjzcn5b5f/files/first.txt
Scan progress: item 2/2; hashed 13 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpjzcn5b5f/files/second.txt
Done: 0 added, 0 updated, 2 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpphl7lqup/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpphl7lqup/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpphl7lqup/files/note.txt
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpphl7lqup/files/note.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpphl7lqup/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpphl7lqup/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpphl7lqup/files/note.txt
Done: 0 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpovyyuw25/files (source=videos, mode=metadata)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpovyyuw25/files (source=videos, mode=metadata)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpovyyuw25/files/movie.mp4
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpovyyuw25/files/movie.mp4
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpovyyuw25/files (source=videos, mode=metadata)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpovyyuw25/files (source=videos, mode=metadata)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpovyyuw25/files/movie.mp4
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpovyyuw25/files/movie.mp4
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_i9i_hpa/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_i9i_hpa/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_i9i_hpa/files/note.txt
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_i9i_hpa/files/note.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_i9i_hpa/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_i9i_hpa/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_i9i_hpa/files/note.txt
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_i9i_hpa/files/note.txt
Done: 0 added, 0 updated, 1 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_i9i_hpa/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_i9i_hpa/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_i9i_hpa/files/note.txt
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp_i9i_hpa/files/note.txt
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsblxj63r/files (source=library, mode=filename)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsblxj63r/files (source=library, mode=filename)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsblxj63r/files/visible.txt
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpsblxj63r/files/visible.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 2 excluded, 0 new failure(s).
Would remove 0 stale document(s) and 0 stale failure record(s):
Dry run only. Re-run with --apply after reviewing these paths.
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpga9iz2zd/files (source=library, mode=filename)
Scanning 3 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpga9iz2zd/files (source=library, mode=filename)
Scan progress: item 1/3; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpga9iz2zd/files/visible.txt
Scan progress: item 3/3; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpga9iz2zd/files/.visible-hidden-name.txt
Done: 3 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 3 excluded, 0 new failure(s).
Would remove 0 stale document(s) and 0 stale failure record(s):
Dry run only. Re-run with --apply after reviewing these paths.
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmprewgznyh/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmprewgznyh/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmprewgznyh/files/note.txt
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmprewgznyh/files/note.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4mklp2vu/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4mklp2vu/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4mklp2vu/files/note.txt
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4mklp2vu/files/note.txt
Done: 1 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4mklp2vu/files (source=library, mode=content)
Scanning 1 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4mklp2vu/files (source=library, mode=content)
Scan progress: item 1/1; hashed 0 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4mklp2vu/files/note.txt
Scan progress: item 1/1; hashed 4 B; elapsed 0s; current: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4mklp2vu/files/note.txt
Done: 0 added, 1 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4mklp2vu/files (source=library, mode=content)
WARNING: 0 candidate files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4mklp2vu/files. Likely causes:
 1. share not mounted (check the configured NAS root: /Volumes/ai-index)
 2. --ext filter or exclusion list excluded everything
 3. directory is genuinely empty
Scanning 0 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4mklp2vu/files (source=library, mode=content)
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Discovering files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4mklp2vu/files (source=library, mode=content)
WARNING: 0 candidate files under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4mklp2vu/files. Likely causes:
 1. share not mounted (check the configured NAS root: /Volumes/ai-index)
 2. --ext filter or exclusion list excluded everything
 3. directory is genuinely empty
Scanning 0 item(s) under /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4mklp2vu/files (source=library, mode=content)
Done: 0 added, 0 updated, 0 skipped/unchanged, 0 oversized content file(s) skipped, 0 image(s) skipped without OCR, 0 persistent failure(s) skipped, 0 existing fallback(s) kept, 0 excluded, 0 new failure(s).
Removing 1 stale document(s) and 0 stale failure record(s):
  document: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4mklp2vu/files/note.txt
Prune applied. Rollback database: /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp4mklp2vu/prune-rollbacks/library-20261122-125620-17265.db
Search: finding full-text matches...
Search: embedding query...
Search: done in 0.0s.
Search: finding full-text matches...
Search: embedding query...
Search: done in 0.0s.
Search: finding full-text matches...
Search: embedding query...
Search: done in 0.0s.
Search: finding full-text matches...
Search: embedding query...
Search: done in 0.0s.
======================================================================
ERROR: test_read_db_reports_legacy_schema_migration (tests.test_index_cli.IndexBehaviorTests.test_read_db_reports_legacy_schema_migration)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/player_one/Projects/library-ai/tests/test_index_cli.py", line 1054, in test_read_db_reports_legacy_schema_migration
    index_cli.read_db()
  File "/Users/player_one/Projects/library-ai/src/index_cli.py", line 527, in read_db
    validate_read_schema(con)
  File "/Users/player_one/Projects/library-ai/src/index_cli.py", line 487, in validate_read_schema
    generation_row = con.execute(
                     ^^^^^^^^^^^^
sqlite3.OperationalError: no such table: index_metadata

======================================================================
FAIL: test_install_merges_managed_entries_and_backs_up_existing_config (tests.test_install_anythingllm_mcp.AnythingLlmMcpInstallerTests.test_install_merges_managed_entries_and_backs_up_existing_config)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/player_one/Projects/library-ai/tests/test_install_anythingllm_mcp.py", line 83, in test_install_merges_managed_entries_and_backs_up_existing_config
    self.assertEqual(
AssertionError: '/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm00[42 chars]thon' != '/private/var/folders/k9/6chb_l7j461_ff6r2w[50 chars]thon'
- /var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpe3lc6uxc/library-ai/.venv/bin/python
+ /private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmpe3lc6uxc/library-ai/.venv/bin/python
? ++++++++


======================================================================
FAIL: test_version_one_additions_bundle_remains_verifiable_and_restorable (tests.test_maintenance.MaintenanceTests.test_version_one_additions_bundle_remains_verifiable_and_restorable)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/player_one/Projects/library-ai/tests/test_maintenance.py", line 351, in test_version_one_additions_bundle_remains_verifiable_and_restorable
    self.assertIn(str(restored), preview["targets"])
AssertionError: '/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp9j15bniz/restored-system-prompt.md' not found in ['/private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp9j15bniz/legacy-restored.db', '/private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp9j15bniz/restored-system-prompt.md', '/private/var/folders/k9/6chb_l7j461_ff6r2wf0cgtm0000gp/T/tmp9j15bniz/legacy-digests']

----------------------------------------------------------------------
Ran 191 tests in 17.868s

FAILED (failures=2, errors=1)

Doctor: checking NAS, Ollama, and AnythingLLM runtime...
{
  "checks": {
    "bounded_fts_smoke": {
      "count": 0,
      "detail": "query completed",
      "ok": true
    },
    "database_locks": {
      "count": 0,
      "detail": {
        "feedback": {
          "database": "/Users/player_one/Projects/library-ai/index/search-feedback.db",
          "exists": true,
          "holders": [],
          "impacts": [],
          "locked": false,
          "stale_metadata": []
        },
        "library": {
          "database": "/Users/player_one/Projects/library-ai/index/library.db",
          "exists": true,
          "holders": [],
          "impacts": [],
          "locked": false,
          "stale_metadata": [
            {
              "command": null,
              "metadata": "pid=14982 command=/Users/player_one/Projects/library-ai/src/index_cli.py scan /Volumes/ai-index/shared --source shared --mode filename",
              "path": "/Users/player_one/Projects/library-ai/index/library.db.write.lock",
              "pid": 14982,
              "reason": "lock is free but owner metadata remains",
              "role": "application_writer",
              "running": false
            }
          ]
        }
      },
      "ok": true
    },
    "embedding_identity": {
      "count": 0,
      "detail": {
        "identity": "nomic-embed-text:0a109f422b47e3a30ba2b10eca18548e944e8a23073ee3f3e947efcf3c45e59f",
        "metadata_rows": 1,
        "stale_documents": 0,
        "stale_scan": "skipped"
      },
      "ok": true
    },
    "expected_mcp_servers": {
      "count": 0,
      "detail": {
        "config": "/Users/player_one/Library/Application Support/anythingllm-desktop/storage/plugins/anythingllm_mcp_servers.json",
        "missing": []
      },
      "ok": true
    },
    "indexed_documents": {
      "count": 0,
      "detail": {
        "count": 60025,
        "minimum": 1
      },
      "ok": true
    },
    "indexed_source_counts": {
      "count": 0,
      "detail": {
        "counts": {
          "backups": 36834,
          "calibre": 912,
          "library": 4309,
          "music": 2436,
          "photos": 13884,
          "shared": 40,
          "videos": 1610
        },
        "expected": [],
        "missing": []
      },
      "ok": true
    },
    "mount_state": {
      "count": 0,
      "detail": "mounted",
      "ok": true
    },
    "ollama_embedding_model": {
      "count": 0,
      "detail": {
        "indexed": "nomic-embed-text:0a109f422b47e3a30ba2b10eca18548e944e8a23073ee3f3e947efcf3c45e59f",
        "running": "nomic-embed-text:0a109f422b47e3a30ba2b10eca18548e944e8a23073ee3f3e947efcf3c45e59f"
      },
      "ok": true
    },
    "quick_check": {
      "count": 0,
      "detail": "skipped in quick mode; run without --quick for a full scan",
      "ok": true
    },
    "required_document_columns": {
      "count": 0,
      "detail": "present",
      "ok": true
    },
    "required_schema": {
      "count": 0,
      "detail": "present",
      "ok": true
    },
    "required_vector_columns": {
      "count": 0,
      "detail": "present",
      "ok": true
    },
    "scan_freshness": {
      "count": 1,
      "detail": {
        "age_hours": null,
        "latest_success_utc": null,
        "maximum_age_hours": 192.0,
        "missing_full_scan_sources": [
          "music"
        ],
        "per_source_full_scan_utc": {
          "backups": "2026-11-22T07:15:27.937453+00:00",
          "library": "2026-11-22T07:02:03.683431+00:00",
          "photos": "2026-11-22T07:07:38.665462+00:00",
          "shared": "2026-11-22T07:15:28.171705+00:00",
          "videos": "2026-11-22T07:02:12.885372+00:00"
        }
      },
      "ok": false
    },
    "schema_version": {
      "count": 1,
      "detail": {
        "expected": 2,
        "installed": 1
      },
      "ok": false
    },
    "unfinished_scan_runs": {
      "count": 0,
      "detail": {
        "count": 0
      },
      "ok": true
    },
    "unresolved_scan_failures": {
      "count": 148,
      "detail": {
        "count": 148
      },
      "ok": false
    }
  },
  "database": "/Users/player_one/Projects/library-ai/index/library.db",
  "issues": [
    "schema_version: {'installed': 1, 'expected': 2}",
    "unresolved_scan_failures: {'count': 148}",
    "scan_freshness: {'latest_success_utc': None, 'age_hours': None, 'maximum_age_hours': 192.0, 'per_source_full_scan_utc': {'backups': '2026-11-22T07:15:27.937453+00:00', 'library': '2026-11-22T07:02:03.683431+00:00', 'photos': '2026-11-22T07:07:38.665462+00:00', 'shared': '2026-11-22T07:15:28.171705+00:00', 'videos': '2026-11-22T07:02:12.885372+00:00'}, 'missing_full_scan_sources': ['music']}"
  ],
  "mode": "quick",
  "ok": false
}
---------------------------------
❯ libstats
Statistics: counting documents and index chunks...
Statistics: summarizing failures and media metadata...
Library index statistics

Overview
- Documents: 60,026
- Search chunks: 188,179 full-text; 188,179 vectors
- Latest indexed record: 2026-11-22 13:02:08
- Database size: 1.9 GiB
- Embedding identity: nomic-embed-text:0a109f422b47e3a30ba2b10eca18548e944e8a23073ee3f3e947efcf3c45e59f
- Documents with stale/missing embedding identity: 0

Documents by source and achieved mode
- backups / content: 6,892
- backups / filename: 29,942
- calibre / content: 904
- calibre / metadata: 8
- library / content: 71
- library / filename: 4,238
- music / content: 341
- music / metadata: 2,095
- photos / content: 9,802
- photos / filename: 60
- photos / metadata: 4,022
- shared / filename: 41
- videos / content: 404
- videos / filename: 868
- videos / metadata: 338

Index quality
- Requested content, achieved metadata: 8
- Fallback reasons: extraction error (8)
- Excluded paths: 0
- Persistent failures: 148
  - backups / extraction: 68
  - calibre / extraction: 62
  - library / extraction: 3
  - photos / extraction: 6
  - videos / extraction: 9

Formats
- jpg (12,364), png (5,950), zip (3,568), [unknown] (2,977), heic (2,841), mov (2,647), svg (2,581), eps (2,456), dxf (2,441), bin (2,014), ini (1,880), txt (1,364), other (16,943)

Video technical metadata
- Metadata records: 3,741
- By source: photos (2,131), videos (1,610)
- Total duration represented: 24d 10h 45m 36s
- Total file size represented: 1.4 TiB
- Video codecs: h264 (1,389), hevc (1,032), png (43), mjpeg (32), mpeg4 (22), msmpeg4v3 (2), other (3)
- Audio codecs: pcm_s16le (1,234), aac (1,004), ac3 (121), eac3 (93), dts (36), mp3 (15), other (24)
- Resolutions: 1920x1080 (747), 1920x1440 (663), 1440x1080 (521), 720x1280 (59), 3840x2160 (55), 1280x960 (42), other (436)

Music metadata
- Metadata records: 2,436
- Total duration represented: 7d 4h 50m
- With artist: 1,128/2,436
- With album: 630/2,436
- With title: 1,170/2,436
- With date: 568/2,436
- With genre: 683/2,436

Photo metadata
- Image metadata records: 11,753
- With camera make/model: 8,614/11,753
- With capture date: 9,456/11,753
- With GPS coordinates: 4,022/11,753
- With image dimensions: 11,693/11,753
- With keywords/description: 2,064/11,753
