# frozen_string_literal: true

FLAC_DIR = 'flac'
MP3_DIR = 'mp3'
XLD_CMD = File.expand_path('~/.bin/xld')
MP3GAIN_CMD = 'mp3gain'
FIND_CMD = '/usr/bin/find'

artists = FileList["#{FLAC_DIR}/*"].map { |p| p.pathmap('%f').unicode_normalize }

task :default do
  print escape('hoge"hage"hige')
end

def notify(str)
  sh %(osascript -e 'display notification "#{str}" sound name "Breeze"')
end

def escape(str)
  str.gsub(/"/, '\"')
end

def sanitize(str)
  str.gsub(/[\s.&]/, '_')
end

def get_files(name)
  flac_files = FileList["#{FLAC_DIR}/#{name}/**/*.flac"].map { |p| escape(p) }
  mp3_files = flac_files.map { |p| p.sub(/#{FLAC_DIR}\//, '') }.pathmap("#{MP3_DIR}/%d/%n.mp3")
  return flac_files, mp3_files
end

# SMB ボリュームでは OS は名前を NFD で返すが、Ruby の glob は NFC に直して返す。
# NFC のパスのままだと、フォルダを列挙した直後の File.exist? が偽になることがあるので、
# ファイルシステムに渡すパスは OS が返す形（NFD）に戻す。
def fs_path(path)
  path.encode('UTF8-MAC').force_encoding('UTF-8')
end

def get_files2(artist, album)
  dir = fs_path("#{FLAC_DIR}/#{artist}/#{album}")
  # 名前を glob パターンに埋め込まず base: で渡す（[ ] { } を含む名前でも拾えるように）
  flac_files = Dir.glob('**/*.flac', base: dir).sort.map { |p| escape(fs_path("#{dir}/#{p}")) }
  mp3_files = flac_files.map { |p| p.sub(/#{FLAC_DIR}\//, '').pathmap("#{MP3_DIR}/%d/%n.mp3") }
  return flac_files, mp3_files
end

def get_folders(name)
  dir = fs_path("#{FLAC_DIR}/#{name}")
  Dir.glob('*', base: dir).sort.map { |p| escape(fs_path("#{dir}/#{p}")) }
end

# dir 以下の *.ext を「dir からの相対パス（拡張子なし）」の一覧で返す。
# Ruby の glob ではなく find で列挙する。OS が返す名前をそのまま受け取るので、
# glob が取りこぼした曲もここには現れる。
def find_tracks(dir, ext)
  out = IO.popen([FIND_CMD, dir, '-type', 'f', '-name', "*.#{ext}", '-print0'], &:read)
  fail "find に失敗しました: #{dir}" unless $?.success?

  track_names(out.force_encoding('UTF-8').split("\0"), dir, ext)
end

# パスの一覧を「dir からの相対パス（拡張子なし）」に揃える。NFC に寄せて比べられるようにする。
def track_names(paths, dir, ext)
  prefix = "#{dir}/".unicode_normalize
  paths.map { |p| p.unicode_normalize.delete_prefix(prefix).delete_suffix(".#{ext}") }
end

# 変換漏れの検出。実在する FLAC・この Rakefile が拾った FLAC・実在する MP3 の
# 3 つの数が揃わなければエラーにする。
def verify_counts(artist, picked_flacs)
  flac_dir = fs_path("#{FLAC_DIR}/#{artist}")
  mp3_dir = fs_path("#{MP3_DIR}/#{artist}")
  flac = find_tracks(flac_dir, 'flac')
  mp3 = File.directory?(mp3_dir) ? find_tracks(mp3_dir, 'mp3') : []
  picked = track_names(picked_flacs, flac_dir, 'flac')
  return if flac.size == picked.size && flac.size == mp3.size

  detail = { '拾えなかった FLAC' => flac - picked, 'MP3 が無い FLAC' => flac - mp3, 'FLAC が無い MP3' => mp3 - flac }
           .reject { |_, names| names.empty? }
           .map { |label, names| "\n  #{label}: #{names.first(5).join(' / ')}#{' ほか' if names.size > 5}" }
  fail "数が合いません: #{artist}（FLAC #{flac.size} / 拾えた FLAC #{picked.size} / MP3 #{mp3.size}）#{detail.join}"
end

def get_length(filename)
  case filename
  when /\.mp3$/
    IO.popen("mp3info -p %S \"#{filename}\"", 'r+') do |io|
      return io.gets.to_i
    end
  when /\.flac$/
    samples = 0
    rate = 0
    IO.popen("metaflac --show-total-samples \"#{filename}\"", 'r+') do |io|
      samples = io.gets.to_i
    end
    IO.popen("metaflac --show-sample-rate \"#{filename}\"", 'r+') do |io|
      rate = io.gets.to_i
    end
    samples / rate
  end
end

rule %r{^#{MP3_DIR}/.+\.mp3} => "%{^#{MP3_DIR},#{FLAC_DIR}}X.flac" do |t|
  p t
  output_path = t.name.pathmap('%d')
  mkdir_p output_path
  sh "#{XLD_CMD} -f mp3 --profile FlacToMp3 -o \"#{output_path}\" \"#{escape(t.source)}\""
  sh "#{MP3GAIN_CMD} -r -c \"#{t.name}\""
end

desc "Convert All"
task :all do
  artists.each do |artist|
    safename = sanitize(artist)
    sh "rake conv2_#{safename}"
  end
end

artists.each do |artist|
  safename = sanitize(artist)

  desc "Convert Folder: #{artist}"
  task "conv2_#{safename}" do
    print %(conver: #{artist}\n)
    picked = []
    albums = get_folders(artist).map { |p| p.pathmap('%f') }
    albums.each do |album|
      print %(  -> #{album}\n)
      flac_files, mp3_files = get_files2(artist, album)
      picked.concat(flac_files)
      #p mp3_files
      #multitask :exec => mp3_files
      #Rake::Task[:exec].invoke()

      flac_files.zip(mp3_files).each do |pair|
        flac = pair[0]
        mp3 = pair[1]
        file mp3 => flac do |t|
          output_path = t.name.pathmap('%d')
          mkdir_p output_path
          sh "#{XLD_CMD} -f mp3 --profile FlacToMp3 -o \"#{output_path}\" \"#{escape(t.prerequisites[0])}\""
          sh "#{MP3GAIN_CMD} -r -c \"#{t.name}\""
          mp3len = get_length(mp3)
          flaclen = get_length(flac)
          print %(mp3:#{mp3len}sec\nflac:#{flaclen}sec\n)
        end
        Rake::FileTask[mp3].invoke
      end
    end
    verify_counts(artist, picked)
    # sh %Q^terminal-notifier -title "flac convert" -message "convert #{safename} completed!" -sound Glass^
    notify("convert #{safename} completed!")
  end
end

desc "Sync"
task :sync do
  sh "rclone sync mp3 akamai:music-flac/mp3 --verbose -i"
end

#
#
#
#
#
#
#
#
#
#
#artists.each do |a|
#  name = a.pathmap('%f').unicode_normalize
#  safename = sanitize(name)
#
#  desc "Convert Folder: #{name}"
#  task "conv_#{safename}" do
#    _, mp3_files = get_files(name)
#    p mp3_files
#    multitask :exec => mp3_files
#    Rake::Task[:exec].invoke()
#    sh %Q^terminal-notifier -title "flac convert" -message "convert #{safename} completed!" -sound Glass^
#  end
#  desc "Validate Folder: #{name}"
#  multitask "validate_#{safename}" do
#    flac_files, mp3_files = get_files(name)
#    flac_files.size.times do |idx|
#      mp3len = get_length(mp3_files[idx])
#      flaclen = get_length(flac_files[idx])
#      if (mp3len - flaclen).abs > 1
#        print("#{flac_files[idx]} #{flaclen} x #{mp3_files[idx]} #{mp3len}\n")
#      end
#    end
#  end
#  task "check_#{safename}" do
#    flac_files, mp3_files = get_files(name)
#    flac_files.size.times do |idx|
#      print("#{flac_files[idx]}\n #{mp3_files[idx]}\n")
#      print("#{get_length(mp3_files[idx])} #{get_length(flac_files[idx])}\n")
#    end
#  end
#  task "gain_#{safename}" do
#    _, mp3_files = get_files(name)
#    mp3_files.each do |f|
#      sh "#{MP3GAIN_CMD} -r -c \"#{f}\""
#    end
#  end
#end
#
#
#desc "convert all"
#task :all do
#  artists.each do |a|
#    name = a.pathmap('%f').unicode_normalize
#    safename = sanitize(name)
#    sh "rake conv_#{safename}"
#  end
#end
#
#task :gain_all do
#  artists.each do |a|
#    name = a.pathmap('%f').unicode_normalize
#    safename = sanitize(name)
#    sh "rake gain_#{safename}"
#  end
#end
#
#desc "不正なファイルがないかチェックする"
#task :validate do
#  bad_flac = FileList["#{MP3_DIR}/**/*.flac"]
#  if bad_flac.size > 0
#    p bad_flac
#  end
#  bad_mp3 = FileList["#{FLAC_DIR}/**/*.mp3"]
#  if bad_mp3.size > 0
#    p bad_mp3
#  end
#end
