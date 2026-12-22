# Override support

## Override Support

Check for custom mastering presets:

### Loading Override
1. Call `load_override("mastering-presets.yaml")` — returns override content if found (auto-resolves path from config)
2. If found: load and apply custom presets
3. If not found: use base genre presets only

### Override File Format

**`{overrides}/mastering-presets.yaml`:**
```yaml
# Custom Mastering Presets

genres:
  dark-electronic:
    cut_highmid: -3         # More aggressive cut
    target_lufs: -12        # Louder master
    compress_ratio: 2.0     # Heavier compression
    compress_attack: 15.0   # Faster attack

  ambient:
    cut_highmid: -1         # Gentle cut
    target_lufs: -16        # Quieter, more dynamic
    compress_ratio: 1.2     # Very light compression

defaults:
  dither_bits: 24           # 24-bit output for archival
```

**Available preset fields:**

| Category | Fields |
|----------|--------|
| Loudness | `target_lufs`, `target_lra` |
| EQ cuts | `cut_highmid`, `cut_highs` |
| EQ high-mid | `eq_highmid_freq`, `eq_highmid_q` |
| EQ highs | `eq_highs_freq`, `eq_highs_q` |
| EQ low shelf | `eq_low_freq`, `eq_low_gain`, `eq_low_q` |
| EQ sub-bass | `eq_sub_cut_freq` |
| EQ options | `eq_linear_phase` |
| Compression | `compress_ratio`, `compress_threshold`, `compress_attack`, `compress_release`, `compress_mix`, `compress_makeup` |
| Multiband | `multiband_enabled`, `multiband_low_crossover`, `multiband_high_crossover`, `multiband_low_ratio`, `multiband_mid_ratio`, `multiband_high_ratio`, `multiband_low_threshold`, `multiband_mid_threshold`, `multiband_high_threshold` |
| Mid/side EQ | `midside_low_gain`, `midside_low_freq`, `midside_high_gain`, `midside_high_freq` |
| Stereo | `stereo_width`, `stereo_bass_mono_freq` |
| De-essing | `deess_enabled`, `deess_freq`, `deess_bandwidth`, `deess_threshold`, `deess_ratio` |
| Limiting | `limiter_lookahead_ms`, `limiter_release_ms` |
| Processing | `dc_filter_freq`, `processing_oversample` |
| Output | `output_bits`, `dither_bits`, `output_sample_rate`, `track_gap` |

### How to Use Override
1. Load at invocation start
2. Check for genre-specific presets when mastering
3. Override presets take precedence over base genre presets (field-level merge)
4. Only specify fields you want to change — unset fields inherit from built-in

**Example:**
- Mastering "dark-electronic" genre
- Override has custom preset
- Result: Apply -3 highmid cut, 2.0:1 compression with 15ms attack, target -12 LUFS

---
