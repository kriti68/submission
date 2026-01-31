# Part 3: Prompt Preparation - Comprehensive Implementation Specification

## Integrity Declaration

"I declare that all written content in this assessment is my own work, created without the use of AI language models or automated writing tools. All technical analysis and documentation reflects my personal understanding and has been written in my own words."

---

## Selected Pull Request for Prompt Preparation

**Repository:** https://github.com/beetbox/beets  
**Pull Request:** https://github.com/beetbox/beets/pull/3145  
**Title:** Playlist plugin - M3U playlist query support  
**Author:** Jan Holthuis ([@Holzhaus](https://github.com/Holzhaus))  
**Merged:** February 17, 2019  
**Related Issue:** https://github.com/beetbox/beets/issues/123

---

## 3.1.1 Repository Context (285 words)

Beets is a sophisticated command-line music library management system addressing fundamental challenges in digital music collection organization. Available at https://github.com/beetbox/beets, it has been under active development since 2010, representing one of the most mature open-source music management solutions.

The core problem beets solves is metadata chaos in digital music libraries. When acquiring music from different sources - ripping CDs, downloading from stores, receiving files from friends - each file comes with inconsistent, incorrect, or missing metadata tags. Artist names might vary ("The Beatles" vs "Beatles, The"), album names could be wrong, track numbers missing, and genres arbitrary, making coherent organization or reliable track finding nearly impossible.

Beets' intended users span multiple categories. Casual music enthusiasts with thousands of tracks use it to automatically organize libraries and fix metadata. Serious audiophiles managing tens of thousands of FLAC files rely on beets' MusicBrainz integration (https://musicbrainz.org) for metadata accuracy. Professional DJs leverage query capabilities and MPD integration for quick track location during performances. Digital music archivists use beets for professional cataloging of institutional collections.

The problem domain requires solving interconnected challenges. First, accurately identifying music files even with completely wrong metadata through acoustic fingerprinting using Chromaprint. Second, fetching authoritative metadata from MusicBrainz through their API. Third, organizing files on disk according to user-defined templates while maintaining database records through the library abstraction. Fourth, providing a powerful query language for complex searches like "all Beatles tracks from 1965-1970 rated 4+ stars."

Beyond core functionality, beets implements a plugin architecture extending capabilities without modifying core code. Over 50 official plugins exist in the beetsplug directory, covering functionality from lyrics fetching to ReplayGain calculation to web interfaces. This extensibility creates an ecosystem where users can customize beets precisely to their workflow needs.



---

## 3.1.2 Pull Request Description (290 words)

This pull request introduces bidirectional M3U playlist integration, fundamentally changing how users interact with existing playlist organization. Before this change, beets had playlist asymmetry - the smartplaylist plugin could generate M3U playlists FROM beets queries, but users couldn't query their library BASED ON existing M3U playlist contents, creating significant workflow gaps for users transitioning from other music management systems.

The changes introduce a new playlist plugin implementing a custom query type integrating into beets' existing query parser. When users write queries like `playlist:favorites`, beets recognizes the "playlist:" prefix, instantiates a PlaylistQuery object, reads the corresponding M3U file, parses contained file paths, and returns matching library items. This seamlessly integrates with all beets commands - `beet ls`, `beet modify`, `beet move`, `beet export`.

The implementation solves non-trivial technical challenges. M3U playlists can contain absolute paths (`/home/user/Music/song.mp3`) or relative paths (`../Music/song.mp3`), with interpretation depending on context. The `relative_to` configuration option provides three modes: paths relative to the library directory (matching beets' organization), paths relative to the playlist file (supporting portable playlists), or paths relative to custom directories (maximum flexibility).

Previous behavior meant users with organized playlists from iTunes, foobar2000, or other software couldn't leverage that organization in beets. Manual query reconstruction was error-prone and couldn't capture playlist-specific organization not mapping to metadata (like "study music" or "workout mix" where songs don't share obvious metadata attributes).

New behavior enables natural workflows: users can create playlists in preferred music players during listening sessions, then immediately use those playlists for beets library operations. After creating a "winter 2019 favorites" playlist, they can run `beet ls playlist:winter_2019 artist:Beatles` to find all Beatles songs in that playlist, bridging the gap between active listening (where playlists are created organically) and library management (where beets excels).



---

## 3.1.3 Acceptance Criteria (Comprehensive - 10 Criteria)

### Criterion 1: Absolute Path Playlist Queries
✓ **When** a user executes a query with the syntax `beet ls playlist:/absolute/path/to/playlist.m3u` where the playlist file exists and contains valid file paths, **the system should** parse the M3U file, extract all file paths (ignoring comment lines starting with #), normalize those paths, match them against the library database by comparing normalized file paths, and return all library items whose `path` attribute matches entries in the playlist, displaying them using the default format or user-specified format string.

**Verification:** Create a playlist at `/tmp/test.m3u` containing 5 known library file paths. Run `beet ls playlist:/tmp/test.m3u` and verify exactly 5 items are returned with correct metadata.

### Criterion 2: Name-Based Playlist Lookup
✓ **When** a user has configured `playlist.playlist_dir: /path/to/playlists` in their beets configuration file and executes a query with the syntax `beet ls playlist:playlistname` (without .m3u extension), **the system should** automatically construct the full path as `/path/to/playlists/playlistname.m3u`, verify the file exists, parse it following the same logic as absolute path queries, and return matching library items, providing a clear error message if the file doesn't exist in the configured directory.

**Verification:** Configure `playlist_dir` to a test directory, create `favorites.m3u` in that directory, run `beet ls playlist:favorites` and verify correct items returned. Run `beet ls playlist:nonexistent` and verify helpful error message.

### Criterion 3: Relative Path Resolution - Library Mode
✓ **When** the configuration specifies `playlist.relative_to: library` and a playlist file contains relative paths like `Music/Artist/Album/Song.mp3`, **the system should** interpret these paths as relative to the library root directory (the `directory` configuration value in beets), join the relative path to the library directory using `os.path.join()`, normalize the resulting absolute path, and match against library items, correctly handling multi-level relative paths including parent directory references (`../`).

**Verification:** Create a playlist with paths like `Beatles/Abbey Road/01 Come Together.mp3` relative to the library root. Configure `relative_to: library`. Verify the query matches the correct files.

### Criterion 4: Relative Path Resolution - Playlist Mode
✓ **When** the configuration specifies `playlist.relative_to: playlist` and a playlist file at `/playlists/workout.m3u` contains relative paths like `../Music/Song.mp3`, **the system should** interpret these paths as relative to the playlist file's directory (`/playlists/`), resolve `../Music/Song.mp3` to `/Music/Song.mp3`, normalize the path, and match against library items, supporting portable playlist workflows where playlist files travel with music directories.

**Verification:** Create a directory structure where playlist and music folders are siblings. Create a playlist using `../` references to the music folder. Configure `relative_to: playlist`. Verify correct matching.

### Criterion 5: Relative Path Resolution - Custom Path Mode
✓ **When** the configuration specifies `playlist.relative_to: /custom/base/path` (an absolute path string), **the system should** interpret all relative paths in playlists as relative to this custom base path, enabling workflows where playlists use paths relative to a network share, external drive mount point, or other custom location, resolving paths using `os.path.join(custom_base, relative_path)` before matching.

**Verification:** Configure `relative_to: /tmp/music_base`. Create a playlist with paths relative to `/tmp/music_base`. Verify matching works correctly.

### Criterion 6: Boolean Query Combination - AND Logic
✓ **When** a user combines a playlist query with other query types using whitespace (implicit AND) such as `beet ls playlist:favorites artist:Beatles year:1965..1970`, **the system should** evaluate the playlist query to get a set of matching items, evaluate the artist query to get another set, evaluate the year range query to get a third set, and return the intersection of all three sets (items matching ALL criteria), demonstrating that playlist queries integrate naturally with beets' boolean query logic.

**Verification:** Create a playlist with 10 songs from various artists. Run `beet ls playlist:test artist:Beatles` and verify only Beatles songs from the playlist are returned.

### Criterion 7: Boolean Query Combination - OR Logic
✓ **When** a user uses explicit OR syntax like `beet ls playlist:favorites , artist:Beatles` (comma separates OR clauses), **the system should** evaluate the playlist query independently, evaluate the artist query independently, and return the union of both result sets (items matching EITHER criteria), showing that playlist queries work with all boolean operators supported by beets' query language.

**Verification:** Create a playlist with non-Beatles songs. Run `beet ls playlist:test , artist:Beatles` and verify results include both playlist items and all Beatles songs in the library.

### Criterion 8: Mixed Absolute and Relative Paths
✓ **When** a single playlist file contains a mix of absolute paths (`/home/user/Music/song1.mp3`) and relative paths (`Music/song2.mp3`), **the system should** correctly identify which paths are absolute using `os.path.isabs()`, process absolute paths directly after normalization, process relative paths according to the `relative_to` configuration, and match all paths correctly regardless of the mix, handling real-world playlists created by different tools.

**Verification:** Create a playlist with both absolute and relative paths. Configure `relative_to: library`. Verify all paths match correctly.

### Criterion 9: Error Handling - Missing Playlist File
✓ **When** a user queries a playlist that doesn't exist using either absolute path (`playlist:/nonexistent/path.m3u`) or name-based lookup (`playlist:nonexistent`), **the system should** detect the missing file during query instantiation or execution, raise a clear, user-friendly exception with a message like "Playlist file not found: /path/to/file.m3u" or "Playlist 'nonexistent' not found in playlist_dir: /configured/path", and exit with an error code rather than silently returning no results, ensuring users know the difference between "playlist exists but has no matching songs" vs "playlist file missing."

**Verification:** Run `beet ls playlist:nonexistent` and verify error message clearly indicates file not found.

### Criterion 10: Cross-Platform Path Compatibility
✓ **When** a playlist created on Windows (containing paths with backslashes like `Music\Beatles\Song.mp3`) is used on Linux/macOS, or vice versa (forward slashes on Windows), **the system should** normalize all path separators to the platform's native separator using `os.path.normpath()`, handle mixed separators gracefully, and successfully match library items regardless of which platform created the playlist or where it's being used, ensuring cross-platform playlist portability.

**Verification:** Create a test playlist with Windows-style backslash paths on a Linux system. Verify matching still works after path normalization.

---

## 3.1.4 Edge Cases (Comprehensive - 6 Cases)

### Edge Case 1: Symbolic Links and Hardlinks in File Paths

**Scenario:** A user's music library contains symbolic links where the actual music files are stored on a NAS (`/mnt/nas/music/`), but they've created symlinks in their home directory (`~/Music -> /mnt/nas/music/`) for convenience. Their playlist was created by a music player that sees the symlinked paths (`/home/user/Music/song.mp3`), but beets tracks the actual file paths (`/mnt/nas/music/song.mp3`). When the user runs `beet ls playlist:favorites`, the direct string comparison of paths will fail because `/home/user/Music/song.mp3` != `/mnt/nas/music/song.mp3`, even though they point to the same file.

**Technical Challenge:** Path normalization must resolve symbolic links to their real paths before comparison. This requires calling `os.path.realpath()` on both playlist paths and library item paths to ensure apples-to-apples comparison. However, realpath resolution can be slow for large playlists (system calls for each path), and may fail if symlinks are broken.

**Handling Strategy:** The implementation should provide a configuration option `playlist.resolve_symlinks` (default: true) that, when enabled, resolves all paths through `os.path.realpath()` before comparison. For performance, implement path resolution caching within a single query execution. For broken symlinks, log warnings but continue processing other paths rather than failing entirely.

**Testing Requirement:** Create a test that creates actual symlinks to test music files, generates a playlist referencing the symlink paths, and verifies matching works. Test both with and without the `resolve_symlinks` option.

### Edge Case 2: Unicode Characters and Non-ASCII Filenames

**Scenario:** A user has a music library with international artists whose names contain Unicode characters - Japanese characters (アーティスト), Arabic (فنان), emoji (🎵), accented Latin characters (Café del Mar). Their playlist manager created an M3U file, but M3U files don't have a standardized encoding specification. The playlist might be saved as UTF-8, Latin-1, Windows-1252, or the system's default encoding. When beets reads the playlist, encoding mismatches cause path strings to be garbled - what should be `/Music/Café/song.mp3` might be read as `/Music/Caf\xe9/song.mp3` (bytes instead of proper Unicode).

**Technical Challenge:** Python 3's default file reading uses the system's default encoding, which varies by platform and locale. A playlist created on Windows (likely CP1252) and read on Linux (likely UTF-8) will fail. Additionally, filesystem path encoding on macOS uses NFD (decomposed) Unicode normalization, while most other systems use NFC (composed), causing `é` to be represented differently at the byte level even though it looks identical.

**Handling Strategy:** 
1. Attempt to open the playlist file with UTF-8 encoding first (most common)
2. If UnicodeDecodeError occurs, try Latin-1 (accepts all byte values)
3. Normalize all Unicode paths using `unicodedata.normalize('NFC', path)` after decoding
4. Provide a configuration option `playlist.encoding` to force a specific encoding
5. Log warnings when encoding detection is ambiguous

**Testing Requirement:** Create test playlists with various Unicode characters, test on both macOS (NFD normalization) and Linux (NFC normalization), verify matching works regardless of encoding and normalization form.

### Edge Case 3: Case Sensitivity and Case-Insensitive Filesystems

**Scenario:** A user on macOS (default HFS+ or APFS in case-insensitive mode) has music files with mixed-case names: `Song.mp3` on disk. Their playlist contains the path as `song.mp3` (all lowercase). On macOS, the filesystem considers these identical, so the music player can play the file using the lowercase path. However, Python's string comparison is case-sensitive - `"Song.mp3" == "song.mp3"` is False. When beets compares playlist paths to library paths using string equality, the match fails despite referring to the same file.

**Technical Challenge:** Detecting filesystem case sensitivity is non-trivial and platform-dependent. Windows and macOS (default) are case-insensitive but case-preserving. Linux is typically case-sensitive. The same code must work correctly on all platforms. Additionally, external drives mounted on Linux might use FAT32 (case-insensitive) or NTFS (configurable), so the filesystem type must be detected, not assumed from the OS.

**Handling Strategy:**
1. Detect filesystem case sensitivity per-volume by attempting to create two files differing only in case
2. Cache the case-sensitivity result per filesystem
3. When comparing paths on case-insensitive filesystems, normalize both paths to lowercase before comparison
4. On case-sensitive filesystems, compare paths exactly as-is
5. Provide override configuration `playlist.case_sensitive: auto|true|false`

**Implementation:**
```python
def is_case_sensitive_filesystem(path):
    # Create test files to detect case sensitivity
    test_dir = os.path.dirname(path)
    test_file1 = os.path.join(test_dir, '.beets_case_test_UPPER')
    test_file2 = os.path.join(test_dir, '.beets_case_test_upper')
    
    try:
        open(test_file1, 'w').close()
        # If filesystem is case-insensitive, both names refer to same file
        exists_lowercase = os.path.exists(test_file2)
        os.remove(test_file1)
        return not exists_lowercase  # Insensitive if lowercase path exists
    except:
        return True  # Assume case-sensitive on error
```

**Testing Requirement:** Test suite must verify correct behavior on both case-sensitive (Linux ext4) and case-insensitive (macOS APFS, Windows NTFS) filesystems. Mock the filesystem detection function for cross-platform CI testing.

### Edge Case 4: Very Large Playlists - Memory and Performance

**Scenario:** A user has a comprehensive "entire library" playlist containing 50,000+ tracks (not uncommon for serious music collectors). The current implementation loads all playlist paths into a Python set in memory during query initialization. With average path lengths of 100 characters, this consumes ~5MB RAM per playlist query instance, which is manageable. However, the playlist parsing involves reading the entire file, splitting into lines, processing each line - for a 5MB M3U file with Unicode characters, this can take several seconds. If the user runs a query like `beet ls playlist:full_library artist:Beatles`, the query parser creates a PlaylistQuery instance (loading 50k paths), creates an ArtistQuery instance, then iterates through potentially the entire library checking both conditions.

**Technical Challenge:** Loading massive playlists causes both memory pressure and parsing latency. The memory usage is compounded if multiple playlist queries run concurrently (user runs multiple beet commands in parallel or uses `OR` clauses with multiple playlists). The O(n*m) matching cost (n library items × m playlists) becomes noticeable at scale.

**Handling Strategy:**
1. **Streaming Parser:** Instead of loading all paths into a set upfront, parse the playlist lazily. However, this breaks the O(1) set lookup optimization, requiring O(n) scan per item. Trade-off: memory vs. CPU.
2. **Hybrid Approach:** For playlists under a threshold (10,000 entries), use in-memory set. For larger playlists, create a temporary SQLite database and use indexed lookups.
3. **Progress Indication:** For large playlists, show progress during parsing: "Parsing playlist: 10000/50000 entries..."
4. **Caching:** Cache parsed playlists keyed by file path + modification time, avoiding reparsing on subsequent queries within the same beets session.

**Implementation Consideration:**
```python
LARGE_PLAYLIST_THRESHOLD = 10000

def parse_playlist(path):
    # Quick scan to estimate size
    with open(path) as f:
        entry_count = sum(1 for line in f if line.strip() and not line.startswith('#'))
    
    if entry_count < LARGE_PLAYLIST_THRESHOLD:
        return _parse_to_set(path)  # Fast set-based matching
    else:
        return _parse_to_temp_db(path)  # Database-backed matching
```

**Testing Requirement:** Generate synthetic playlists of various sizes (100, 1000, 10000, 100000 entries). Benchmark parsing time and memory usage. Verify performance doesn't degrade linearly.

### Edge Case 5: Concurrent Playlist File Modifications

**Scenario:** A user has their music player open and running while simultaneously using beets. The music player auto-updates a playlist file (`currently_playing.m3u`) as songs play. The user runs `beet ls playlist:currently_playing` while the music player is mid-write to the playlist file. Python's file I/O could encounter several problems: (1) reading partially-written content (incomplete lines, truncated paths), (2) the file being locked on Windows (PermissionError), (3) the file being deleted/recreated atomically by the music player (FileNotFoundError mid-read), or (4) the file being replaced by a rename operation while open (stale file descriptor).

**Technical Challenge:** File system atomicity guarantees vary by platform. POSIX systems allow reading files being written (but content may be incomplete). Windows locks files by default. The plugin must handle these race conditions gracefully rather than crashing or returning incorrect results.

**Handling Strategy:**
1. **Atomic Read:** Read the entire file into memory in one operation rather than streaming, minimizing the window for mid-modification issues
2. **Retry Logic:** If PermissionError (Windows lock) occurs, retry with exponential backoff (3 attempts max)
3. **Ignore Partial Lines:** If the file ends mid-line (incomplete write), ignore the incomplete line rather than failing
4. **Modification Timestamp Check:** After reading, check if file mtime changed during read; if so, re-read
5. **Clear Error Messages:** If file is persistently locked or unavailable, provide clear error: "Playlist file is locked by another application"

**Implementation:**
```python
def safe_read_playlist(path, max_retries=3):
    for attempt in range(max_retries):
        try:
            mtime_before = os.path.getmtime(path)
            with open(path, 'r', encoding='utf-8') as f:
                content = f.read()
            mtime_after = os.path.getmtime(path)
            
            if mtime_before == mtime_after:
                return content  # File stable during read
            # File modified during read - retry
        except PermissionError:
            if attempt < max_retries - 1:
                time.sleep(0.1 * (2 ** attempt))  # Exponential backoff
                continue
            raise
    
    raise RuntimeError("Playlist file unstable (repeatedly modified during read)")
```

**Testing Requirement:** Create integration tests that simulate concurrent file modifications (separate thread continuously writing to playlist while tests read). Verify graceful handling of PermissionError, incomplete writes, and file replacements.

### Edge Case 6: Extended M3U Features and Metadata

**Scenario:** The M3U format has an extended variant (EXTM3U) that includes metadata like `#EXTINF:123,Artist - Title` before each file path. Some playlist creators include complex metadata, Unicode artist names in the EXTINF lines, or proprietary extensions like `#EXTVLCOPT` (VLC media player). Additionally, some M3U files contain URLs (streaming radio stations, `http://example.com/stream.mp3`) or protocol-specific paths (`file:///path/to/song.mp3`, `smb://nas/music/song.mp3`) instead of local file paths.

**Technical Challenge:** The current implementation focuses on parsing file paths and ignoring comments (lines starting with `#`). However, distinguishing between local file paths (which should be matched against the library) and URLs or remote paths (which should be skipped) requires URL parsing. Additionally, the `file://` URL scheme needs to be converted to a local path (`file:///home/user/song.mp3` → `/home/user/song.mp3`), handling URL encoding (`%20` for spaces, etc.).

**Handling Strategy:**
1. **URL Detection:** Use `urllib.parse.urlparse()` to detect URLs in playlist entries
2. **Scheme Filtering:** Skip entries with schemes other than `file://` or no scheme (local paths)
3. **File URL Conversion:** Convert `file://` URLs to local paths using `urllib.parse.unquote()` and path extraction
4. **EXTINF Parsing:** Extract the file path from the line following `#EXTINF` metadata
5. **Graceful Skipping:** Log info messages for skipped entries (URLs, network paths) rather than warnings

**Implementation:**
```python
from urllib.parse import urlparse, unquote

def parse_playlist_entry(line):
    """
    Parse a single playlist line, handling URLs and file:// schemes.
    Returns local file path or None if entry should be skipped.
    """
    line = line.strip()
    
    # Parse as URL to detect scheme
    parsed = urlparse(line)
    
    if parsed.scheme == 'file':
        # Convert file:// URL to local path
        path = unquote(parsed.path)
        # On Windows, file:///C:/path needs special handling
        if path.startswith('/') and len(path) > 2 and path[2] == ':':
            path = path[1:]  # Remove leading / from /C:/path
        return path
    elif parsed.scheme in ('http', 'https', 'ftp', 'smb', 'nfs'):
        # Remote URL - skip
        logger.info(f"Skipping remote URL: {line}")
        return None
    elif parsed.scheme == '':
        # No scheme - treat as local path
        return line
    else:
        logger.warning(f"Unknown URL scheme: {parsed.scheme}")
        return None
```

**Testing Requirement:** Create test playlists containing EXTINF metadata, file:// URLs, http:// URLs, and network paths. Verify that local file paths are correctly extracted and matched, while remote/network paths are gracefully skipped with appropriate logging.

---

## 3.1.5 Initial Prompt (490 words)

You are implementing a comprehensive playlist query feature for beets (https://github.com/beetbox/beets), a Python music library management system. Create a plugin enabling users to query their music library based on M3U playlist file contents, establishing bidirectional playlist integration.

**Repository Context:** Beets provides a robust plugin ecosystem with database abstraction layer (SQLite), query language parser, plugin discovery via Python entry points, and configuration management using confuse. Your plugin will register a "playlist" query type via the queries() hook.

**Plugin Structure (beetsplug/playlist.py):**

```python
class PlaylistPlugin(plugins.BeetsPlugin):
    def __init__(self):
        super(PlaylistPlugin, self).__init__()
        self.config.add({
            'relative_to': 'library',  # 'library' | 'playlist' | '<custom_path>'
            'playlist_dir': '',         # Directory for name-based lookup
        })
    
    def queries(self):
        return {
            'playlist': PlaylistQuery
        }
```

**Query Class:** Extend `dbcore.FieldQuery` to implement playlist matching:

```python
class PlaylistQuery(dbcore.FieldQuery):
    def __init__(self, pattern, config):
        self.pattern = pattern
        self.config = config
        self.playlist_path = self._resolve_playlist_path()
        self.playlist_items = self._parse_playlist()
    
    def match(self, item):
        normalized_item_path = self._normalize_path(item.path)
        return normalized_item_path in self.playlist_items
```

**Path Resolution:** Handle both absolute and name-based lookup:
- If `pattern` is absolute, use directly
- Otherwise, construct from `playlist_dir`: `os.path.join(playlist_dir, pattern + '.m3u')`

**M3U Parsing:**

```python
def _parse_playlist(self):
    paths = set()
    try:
        with open(self.playlist_path, 'r', encoding='utf-8') as f:
            for line in f:
                line = line.strip()
                if line.startswith('#') or not line:
                    continue
                resolved_path = self._resolve_playlist_entry(line)
                if resolved_path:
                    paths.add(self._normalize_path(resolved_path))
    except UnicodeDecodeError:
        # Fallback to Latin-1 encoding
        pass
    return paths
```

**Path Normalization Pipeline:**
1. Convert relative to absolute based on `relative_to` configuration (library/playlist/custom)
2. Normalize separators with `os.path.normpath()`
3. Optionally resolve symlinks with `os.path.realpath()`
4. Handle case-insensitive filesystems by lowercasing paths

**Core Integration:** Modify `beets/library.py` query parser to check plugin-registered query types:

```python
if ':' in query_part:
    prefix, value = query_part.split(':', 1)
    for plugin in plugins.find_plugins():
        if hasattr(plugin, 'queries'):
            query_types = plugin.queries()
            if prefix in query_types:
                return query_types[prefix](value, self.config)
```

**Testing Requirements:** Create `test/test_playlist.py` covering:
- Absolute path queries with various formats
- Name-based lookup with playlist_dir
- All three relative_to modes (library, playlist, custom)
- Mixed absolute/relative paths
- Cross-platform compatibility (mocked)
- Unicode filenames and encodings
- Error handling for missing files
- Boolean combination with other query types

**Acceptance Criteria Reference:** Your implementation must satisfy all criteria in section 3.1.3, particularly path resolution correctness, relative_to modes, boolean query integration, and cross-platform compatibility.

**Edge Cases:** Address symlink resolution, Unicode handling with encoding detection, filesystem case sensitivity, and performance optimization for large playlists (section 3.1.4).

**Documentation:** Create `docs/plugins/playlist.rst` with introduction, configuration, usage examples, troubleshooting, and technical details following beets documentation style.

**Code Quality:** Follow PEP 8, use beets utility functions, include comprehensive docstrings, handle errors gracefully with `self._log`, and use type hints appropriately.

**Entry Point:** Update `setup.py` to register the plugin under `beets.plugins` entry point group.

Your implementation should be production-ready, fully tested, well-documented, and integrate seamlessly with beets' architecture.



---