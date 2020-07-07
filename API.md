 A job consists of a source video file and one or more outputs. Each encoding job is described using JSON (see [Examples](#examples)).

An output can have the following attributes:

| Attribute | Type | Description |
|---|---|---|
| archive_format | string | Specifies the archive format. Allowed values: tar, zip |
| archive_name | string | The name of the archive |
| audio_codec | string | The audio codec to use. Allowed values: aac, copy |
| audio_bitrate | string | The audio bitrate of the output |
| bufsize | string | The VBV buffer size |
| channels | int | The number of audio channels |
| crf | int | Constant rate factor |
| disable_scenecut | bool | Disable scene cut detection |
| filename | string | The name of the encoded file. Not applicable to HLS output |
| gop | int | GOP length (frames) |
| height | int | Height of the encoded video |
| hls_encrypt | bool | Whether to encrypt the HLS segments or not |
| hls_single_file | bool | Generate a single file with byte range addressing |
| hls_segment_filename | string | Specifies a custom name for the video segments |
| hls_segment_type | string | Generate MPEG-2 TS or fragmented MP4 files. Allowed values: mpegts, fmp4 |
| hls_time | int | Segment duration in seconds |
| location | string | Required. The URL of the S3 bucket to store the encoded file(s) |
| max_bitrate | string | The maximum allowed video bitrate |
| level | string | The level corresponding to the selected profile |
| preset | string | The preset to use |
| profile | string | The profile to use |
| sample_rate | int | Audio sample rate, e.g. 48000 |
| skip_audio | bool | Leave the audio out of the output |
| skip_video | bool | Leave the video out of the output |
| two_pass | bool | Whether to do a 2 pass encode or not |
| type | string | The type of the output. Allowed values: hls, file |
| video_bitrate | string | The target bitrate |
| video_codec | string | The video codec to use for encoding. Allowed values: copy, libx264, libx265 |
| width | int | Width of the encoded video |

### Examples

Encodes a 720p version from the input and writes the output (encoded_720p.mp4) to the S3 bucket (encoded.videos):

```json
{
	"source": "s3://input.videos/video.mp4",
	"outputs":[{
		"location": "s3://encoded.videos/",
		"filename": "encoded_720p.mp4",
		"video_codec": "libx264",
		"video_bitrate": "1100k",
		"max_bitrate": "1500k",
		"gop": 48,
		"disable_scenecut": true,
		"width": 1280,
		"height": 720,
		"profile": "high",
		"level": "4.2",
		"preset": "slow",
		"audio_codec": "copy"
	}]
}
```

**Transmux an MP4 file to QuickTime**

```json
{
	"source": "s3://input.videos/video.mp4",
	"outputs":[{
		"location": "s3://encoded.videos/",
		"filename": "output.mov",
		"video_codec": "copy",
		"audio_codec": "copy"
	}]
}
```

**Generate an encrypted HLS stream and package the output files in a zip file**

*Note: The filename attribute is not specified when generating HLS files*
```json
{
	"source": "s3://input.videos/video.mp4",
	"outputs":[{
		"location": "s3://encoded.videos/",
		"video_codec": "libx264",
		"video_bitrate": "1100k",
		"max_bitrate": "1500k",
		"gop": 48,
		"disable_scenecut": true,
		"width": 1280,
		"height": 720,
		"profile": "high",
		"level": "4.2",
		"preset": "slow",
		"audio_codec": "copy",
		"type": "hls",
		"hls_time": 6,
		"hls_encrypt": true,
		"hls_segment_filename": "fileSequence%d.ts",
		"archive_format": "zip",
		"archive_name": "encoded_720p.zip"
	}]
}
```

**Generate a fragmented MP4 HLS stream**

```json
{
	"source": "s3://webteq.videos/sintel_trailer-1080p.mp4",
	"outputs":[{
		"location": "s3://webteq.encodes/fmp4/",
		"video_codec": "libx264",
		"video_bitrate": "1100k",
		"max_bitrate": "1500k",
		"gop": 48,
		"width": 1280,
		"height": 720,
		"profile": "high",
		"level": "4.2",
		"audio_codec": "copy",
		"type": "hls",
		"hls_time": 6,
		"hls_segment_type": "fmp4"
	}]
}
```
 
**Audio only**

Generates an audio-only file from the video input:

```json
{
	"source": "s3://input.videos/video.mp4",
	"outputs":[{
		"location": "s3://encoded.videos/",
		"filename": "audio.mp4",
		"audio_codec": "aac",
		"channels": 2,
		"sample_rate": 48000,
		"skip_video": true
	}]
}
```