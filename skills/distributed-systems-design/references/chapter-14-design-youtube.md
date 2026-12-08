# Chapter 14: Design YouTube

## DECISION GATE
**This chapter applies when ANY are true:**
- [ ] System must support video upload and playback/streaming at scale
- [ ] Need to design a video sharing platform (YouTube, Netflix, Hulu, TikTok, etc.)
- [ ] System requires video transcoding/encoding pipeline
- [ ] Need to serve video content globally via CDN
- [ ] System must handle large binary file uploads (video/audio) with post-processing
- [ ] Need to design a media processing DAG (directed acyclic graph) pipeline

**This chapter does NOT apply when:**
- [ ] System deals only with text or small image content (no video)
- [ ] Video is not a core feature (e.g., a chat system that happens to support video links)
- [ ] Single-region, small-scale deployment with no streaming needs
- [ ] Real-time video conferencing (WebRTC) -- different architecture entirely

## DETECTION CHECKLIST
Signs this chapter's knowledge is needed:
- [ ] Design mentions "video" or "streaming" as a core requirement
- [ ] System needs to accept large file uploads and process them asynchronously
- [ ] Design lacks a CDN layer for serving video content
- [ ] No discussion of video transcoding or multi-resolution encoding
- [ ] No mention of streaming protocols (HLS, DASH, etc.)
- [ ] Upload flow sends video directly to application servers instead of blob storage
- [ ] No parallelism in the video processing pipeline
- [ ] Missing pre-signed URL pattern for secure uploads
- [ ] No cost optimization strategy for CDN delivery
- [ ] Video metadata and video binary are stored/served through the same path

## PROBLEM -> COMPONENT FIT TABLE
| Problem/Requirement | Component/Technique | Why It Fits | Tradeoff |
|---------------------|---------------------|-------------|----------|
| Store raw uploaded videos | Blob storage (e.g., S3) | Designed for large binary objects; scalable and durable | Cost grows with volume; not queryable |
| Serve videos with low latency globally | CDN (e.g., CloudFront, Akamai) | Edge servers close to users minimize latency | Expensive at scale ($150K/day at 5M DAU) |
| Convert videos to multiple formats/resolutions | Transcoding servers / encoding pipeline | Enables playback on diverse devices and bandwidths | Computationally expensive and time-consuming |
| Orchestrate complex video processing tasks | DAG (Directed Acyclic Graph) model | Allows flexible, parallel task pipelines (inspection, encoding, thumbnails, watermarks) | Adds architectural complexity |
| Manage transcoding task scheduling | Resource manager (task queue + worker queue + running queue) | Efficient allocation of workers to prioritized tasks | Complex to implement; single point of failure risk |
| Store video metadata (title, size, format) | Metadata DB (sharded + replicated) | Structured data with high read volume; needs availability | Sharding adds operational overhead |
| Speed up metadata reads | Metadata cache | High read:write ratio for video metadata | Cache invalidation complexity |
| Decouple pipeline stages | Message queues between modules | Enables parallelism; modules don't block on each other | Adds latency per hop; message ordering concerns |
| Secure video uploads | Pre-signed URLs | Only authorized users upload to the correct location | URL expiration management needed |
| Protect copyrighted content | DRM / AES encryption / visual watermarking | Prevents unauthorized distribution | DRM adds playback complexity; watermarks reduce quality |
| Handle upload failures gracefully | GOP-based chunked upload with resumption | Failed chunks can be retried without re-uploading entire video | Client-side splitting logic needed |
| Notify client of transcoding completion | Completion queue + completion handler | Async notification pattern; decouples transcoding from API | Eventual consistency for video availability |

## IMPLEMENTATION CHECKLIST

### Before Starting (Scope the Problem)
- [ ] What features are in scope? (Upload + watch only? Or also comments, likes, subscriptions, recommendations?)
- [ ] What clients need support? (Mobile apps, web browsers, smart TV)
- [ ] How many daily active users (DAU)?
- [ ] What is the average daily time spent on the product?
- [ ] Do we need to support international users?
- [ ] What video resolutions and formats must be supported?
- [ ] Is encryption/DRM required?
- [ ] What is the maximum allowed video file size?
- [ ] Can we leverage existing cloud infrastructure (AWS, GCP, Azure)?

### High-Level Design Steps
- [ ] Step 1: Identify the two core flows -- video uploading and video streaming
  - Verify: Both flows are clearly separated in the architecture
- [ ] Step 2: Establish three top-level components -- Client, CDN, API servers
  - Verify: Video streaming goes through CDN; everything else goes through API servers
- [ ] Step 3: Design the video upload flow with all components (original storage, transcoding servers, transcoded storage, CDN, completion queue, completion handler, metadata DB/cache)
  - Verify: Upload flow shows parallel paths for (a) actual video upload and (b) metadata update
- [ ] Step 4: Design the video streaming flow -- client streams directly from CDN
  - Verify: No video bytes flow through API servers during playback

### Deep Dive Steps
- [ ] Step 1: Design the video transcoding pipeline
  - Verify: Supports multiple output formats (360p, 480p, 720p, 1080p, 4K) and codecs (H.264, VP9, HEVC)
- [ ] Step 2: Design the DAG model for video processing
  - Verify: Original video splits into video, audio, and metadata streams; video stream fans out to inspection, encoding, thumbnail, watermark tasks
- [ ] Step 3: Design the video transcoding architecture (preprocessor, DAG scheduler, resource manager, task workers, temporary storage)
  - Verify: Each component has clear responsibilities; pipeline supports parallelism
- [ ] Step 4: Design the preprocessor
  - Verify: Handles video splitting by GOP alignment, DAG generation from config files, and caching of segmented data in temporary storage
- [ ] Step 5: Design the DAG scheduler
  - Verify: Splits DAG into stages and populates task queue in resource manager
- [ ] Step 6: Design the resource manager with 3 queues (task, worker, running) + task scheduler
  - Verify: Task scheduler picks highest-priority task, matches to optimal worker, tracks in running queue
- [ ] Step 7: Apply speed optimizations -- parallelize upload by GOP, place upload centers close to users, introduce message queues for pipeline parallelism
  - Verify: Loosely coupled system with message queues between every pipeline stage
- [ ] Step 8: Apply safety optimizations -- pre-signed upload URLs, DRM, AES encryption, visual watermarking
  - Verify: Upload flow uses pre-signed URL pattern (client -> API server -> pre-signed URL -> upload to storage)
- [ ] Step 9: Apply cost-saving optimizations for CDN
  - Verify: Long-tail distribution exploited; popular videos on CDN, others on video servers; region-aware distribution

### After Design (Wrap-Up)
- [ ] Discussed scaling the API tier horizontally (stateless servers)
- [ ] Discussed scaling the database (replication and sharding)
- [ ] Mentioned live streaming differences (higher latency requirements, lower parallelism, stricter error handling)
- [ ] Discussed video takedowns (copyright, illegal content detection during upload + user flagging)
- [ ] Addressed error handling for every component in the pipeline

## KEY CONCEPTS

### Video Transcoding (Video Encoding)
**Definition:** The process of converting a video format to other formats (MPEG, HLS, etc.) which provide the best video streams possible for different devices and bandwidth capabilities. Bitrate is the rate at which bits are processed over time; higher bitrate means higher video quality but requires more processing power and bandwidth.
**When to use:** Always needed when supporting multiple devices, resolutions, and network conditions
**When NOT to use:** Single-format, single-device systems with no bandwidth variation
**Correct usage:** Encode into multiple resolutions (360p, 480p, 720p, 1080p, 4K) and multiple codecs; use DAG pipeline for parallel processing
**Misuse indicators:** Transcoding synchronously during upload (blocking the user); encoding only one resolution; not separating audio and video encoding
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Supports all devices and bandwidths | Computationally expensive and time-consuming |
| Enables adaptive bitrate streaming | Storage multiplied per resolution/codec combo |
| Better user experience across network conditions | Requires complex pipeline infrastructure |

### Directed Acyclic Graph (DAG) Model
**Definition:** A programming model that defines video processing tasks in stages so they can be executed sequentially or in parallel. Used by Facebook's streaming video engine. Client programmers define what tasks to execute via configuration files.
**When to use:** When different content creators have different video processing requirements (watermarks, thumbnails, HD vs. non-HD) and you need flexibility and parallelism
**When NOT to use:** Simple single-path encoding with no customization needed
**Correct usage:** Original video is split into video, audio, and metadata streams. Video stream fans out to tasks (inspection, transcoding, thumbnail, watermark). Audio goes to audio encoding. All merge at assemble stage.
**Misuse indicators:** Hardcoding a fixed pipeline with no configurability; processing all tasks sequentially when they could be parallel
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Flexible -- creators define their own pipelines | More complex to implement and debug |
| High parallelism -- independent tasks run concurrently | Requires DAG scheduler and resource manager |
| Extensible -- new task types added easily | Configuration errors can break pipelines |

### Group of Pictures (GOP)
**Definition:** A group/chunk of frames arranged in a specific order. Each chunk is an independently playable unit, usually a few seconds in length. Used for video splitting in the preprocessor.
**When to use:** When splitting video for parallel upload or parallel encoding
**When NOT to use:** When working with very short clips that don't benefit from splitting
**Correct usage:** Split video by GOP alignment on the client side for parallel upload; preprocessor handles GOP alignment for older clients that don't support client-side splitting
**Misuse indicators:** Splitting video at arbitrary byte boundaries instead of GOP boundaries
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Enables resumable uploads (retry individual chunks) | Client-side complexity for splitting |
| Enables parallel encoding of chunks | Some old devices/browsers can't do client-side splitting |
| Each chunk is independently playable | Slight overhead for GOP headers |

### Pre-signed Upload URL
**Definition:** A URL generated by the API server that gives access permission to upload to a specific object in blob storage (e.g., Amazon S3). Ensures only authorized users upload videos to the right location.
**When to use:** Whenever users upload large files directly to blob storage, bypassing API servers
**When NOT to use:** Small file uploads that can go through API servers directly
**Correct usage:** (1) Client requests pre-signed URL from API server, (2) API server returns pre-signed URL, (3) Client uploads video directly to storage using the URL
**Misuse indicators:** Uploading video through API servers (wasting API server bandwidth); generating URLs without authentication checks
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Offloads upload traffic from API servers | URL management and expiration handling needed |
| Secure -- only authorized users can upload | Requires cloud storage support for pre-signed URLs |
| Scales independently of API tier | Client must handle the two-step upload flow |

### Streaming Protocols
**Definition:** A standardized way to control data transfer for video streaming. Streaming means the device continuously receives video streams from remote source, loading a little bit of data at a time (unlike downloading the whole video first).
**When to use:** Any video playback system
**When NOT to use:** File download scenarios (non-streaming)
**Correct usage:** Choose the right protocol for your client ecosystem
**Misuse indicators:** Using a single protocol that doesn't cover all target devices; not supporting adaptive bitrate
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Immediate playback without full download | Protocol compatibility varies by device |
| Adaptive bitrate adjusts to network conditions | Multiple protocol support increases complexity |

**Popular streaming protocols:**
- MPEG-DASH (Dynamic Adaptive Streaming over HTTP)
- Apple HLS (HTTP Live Streaming)
- Microsoft Smooth Streaming
- Adobe HTTP Dynamic Streaming (HDS)

### Encoding Formats
**Definition:** Video encoding formats contain two parts: a container (.avi, .mov, .mp4) which holds the video file, audio, and metadata; and codecs (H.264, VP9, HEVC) which are compression/decompression algorithms that reduce video size while preserving quality.
**When to use:** Always relevant when designing video storage and delivery
**When NOT to use:** N/A -- always applies to video systems
**Correct usage:** Support multiple containers and codecs to maximize device compatibility
**Misuse indicators:** Supporting only one codec; not considering codec licensing costs
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| H.264: widest compatibility | H.264: less efficient compression than newer codecs |
| VP9: royalty-free, good compression | VP9: less hardware decoder support |
| HEVC: best compression ratio | HEVC: patent licensing complexity |

## ARCHITECTURE WALKTHROUGH

### Component Map
| Component | Role | Technology Options |
|-----------|------|-------------------|
| Client | Watches/uploads videos on various devices | Mobile apps, web browser, smart TV |
| Load balancer | Distributes requests evenly among API servers | Nginx, AWS ALB, HAProxy |
| API servers | Handles everything except video streaming (feed, metadata, upload URLs, signup) | Stateless application servers |
| Original storage | Stores raw uploaded videos as blobs | Amazon S3, Azure Blob Storage, GCS |
| Transcoded storage | Stores transcoded video files | Amazon S3, Azure Blob Storage, GCS |
| Metadata DB | Stores video metadata (URL, size, resolution, format, user info) | Sharded + replicated relational or NoSQL DB |
| Metadata cache | Caches video metadata and user objects for performance | Redis, Memcached |
| CDN | Caches and serves transcoded videos from edge servers closest to users | CloudFront, Akamai, Cloudflare |
| Completion queue | Message queue for video transcoding completion events | Kafka, RabbitMQ, SQS |
| Completion handler | Workers that pull events from completion queue and update metadata DB/cache | Custom consumer workers |
| Preprocessor | Splits video by GOP, generates DAG from config, caches segments in temp storage | Custom service |
| DAG scheduler | Splits DAG into stages and populates task queue in resource manager | Custom scheduler |
| Resource manager | Manages task queue, worker queue, running queue, and task scheduler | Custom orchestrator |
| Task workers | Execute tasks defined in DAG (watermark, encode, thumbnail, merge) | Specialized worker pools |
| Temporary storage | Stores intermediate data (metadata in memory, video/audio in blob) during processing | Memory cache + blob storage |

### Data Flow

#### Video Upload Flow (Flow a: actual video)
1. User uploads video to original storage (blob storage) -- ideally split by GOP and uploaded via pre-signed URL
2. Transcoding servers fetch videos from original storage and start transcoding
3. Once transcoding is complete, two parallel paths execute:
   - 3a. Transcoded videos are sent to transcoded storage
   - 3b. Transcoding completion events are queued in the completion queue
4. 3a.1. Transcoded videos are distributed to CDN
5. 3b.1. Completion handler pulls event data from the queue
6. 3b.1.a and 3b.1.b. Completion handler updates the metadata database and cache
7. API servers inform the client that the video is successfully uploaded and ready for streaming

#### Video Upload Flow (Flow b: metadata update)
1. While the video is being uploaded, the client in parallel sends a request to update video metadata (file name, size, format, etc.)
2. Request goes through load balancer to API servers
3. API servers update the metadata cache and database

#### Video Streaming Flow
1. Client requests a video to play
2. Video is streamed directly from the nearest CDN edge server
3. No video bytes pass through API servers

#### Video Transcoding Pipeline Flow
1. Preprocessor receives raw video
2. Preprocessor splits video by GOP alignment
3. Preprocessor generates DAG from configuration files
4. Preprocessor caches GOPs and metadata in temporary storage
5. DAG scheduler splits DAG graph into stages and puts tasks in resource manager's task queue
6. Task scheduler in resource manager picks highest-priority task from task queue
7. Task scheduler finds optimal worker from worker queue
8. Task scheduler instructs chosen worker; binds task/worker info in running queue
9. Task worker executes the task (encode, thumbnail, watermark, merge, etc.), reading/writing intermediate data to temporary storage
10. Task scheduler removes job from running queue when done
11. Encoded video is the final output (e.g., funny_720p.mp4)

### API Design
| Endpoint | Method | Parameters | Response |
|----------|--------|------------|----------|
| /upload | POST | (none -- triggers pre-signed URL generation) | Pre-signed upload URL |
| (pre-signed URL) | PUT | Video binary data (by GOP chunk) | Upload confirmation |
| /metadata | POST/PUT | video_url, size, resolution, format, user_info, title | Metadata update confirmation |
| /stream/{video_id} | GET | resolution (optional) | Redirects to CDN URL / streaming manifest |

### Data Model
| Table/Store | Fields | Purpose |
|-------------|--------|---------|
| videos (Metadata DB) | video_id, title, description, upload_url, size, resolution, format, status, user_id, created_at | Stores video metadata |
| users (Metadata DB) | user_id, name, email, channel_info | Stores user/creator information |
| original_storage (Blob) | video_id -> raw binary | Stores original uploaded video files |
| transcoded_storage (Blob) | video_id_resolution.format -> encoded binary | Stores encoded video files (e.g., funny_720p.mp4) |
| temporary_storage (Memory + Blob) | Metadata in memory, video/audio chunks in blob | Intermediate processing data; freed after encoding completes |

## ALGORITHM/TECHNIQUE COMPARISON

### Parallel Upload by GOP Splitting
**How it works:**
1. Client splits the original video into smaller chunks by GOP alignment
2. Each GOP chunk is uploaded independently to original storage
3. If a chunk upload fails, only that chunk is retried (resumable upload)

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| GOP size | Length of each independently playable chunk | A few seconds |
| Max file size | Maximum allowed video size | 1 GB (per the chapter's scope) |

**Pros:**
- Fast resumable uploads
- Failed chunks retried independently
- Parallel upload of multiple chunks

**Cons:**
- Client-side splitting logic required
- Old clients/browsers may not support it (server falls back to doing the split)

**When to choose this:** Large video uploads over unreliable networks; always for mobile clients
**Real-world usage:** YouTube, most modern video platforms

### Message Queue Decoupling for Pipeline Parallelism
**How it works:**
1. Place message queues between every stage of the encoding pipeline (download -> encode -> upload)
2. Each module reads from its input queue and writes to its output queue
3. Modules can process jobs in parallel without waiting for upstream to finish current item

**Pros:**
- Modules are loosely coupled
- Each stage scales independently
- Higher throughput via parallelism

**Cons:**
- Added latency per message hop
- Message ordering and deduplication complexity
- More infrastructure to manage

**When to choose this:** Any multi-stage processing pipeline at scale
**Real-world usage:** Facebook video processing, Netflix encoding pipeline

### CDN Cost Optimization Strategies
**How it works:**
1. Serve only the most popular videos from CDN; serve long-tail content from high-capacity video servers
2. For less popular content, skip encoding all resolutions; encode on-demand for short videos
3. Distribute region-popular videos only to that region's CDN, not globally
4. Build your own CDN and partner with ISPs (Comcast, AT&T, Verizon) for large-scale operations

**Pros:**
- Significant cost reduction (CDN is ~$150K/day at 5M DAU)
- Better resource utilization based on actual demand

**Cons:**
- Requires analytics on content popularity and viewing patterns
- ISP partnerships are complex to establish
- Building own CDN is a massive undertaking

**When to choose this:** At YouTube/Netflix scale where CDN costs dominate infrastructure spend
**Real-world usage:** Netflix (builds own CDN, partners with ISPs), YouTube

### Summary Comparison Table
| Approach | Best For | Weakness | Real-World Usage |
|----------|----------|----------|-----------------|
| GOP-based parallel upload | Large file uploads on unreliable networks | Old client compatibility | YouTube, Vimeo |
| Message queue decoupling | Multi-stage processing pipelines | Added latency and infrastructure | Facebook, Netflix |
| CDN + video server hybrid | Cost optimization for long-tail content | Requires popularity analytics | Netflix, YouTube |
| Pre-signed URL upload | Secure direct-to-storage uploads | Two-step flow complexity | AWS S3, Azure Blob |

## DESIGN REVIEW CRITERIA

### Completeness
- [ ] Video upload flow clearly defined with all components?
- [ ] Video streaming flow clearly defined (CDN-based)?
- [ ] Transcoding pipeline fully specified (preprocessor, DAG scheduler, resource manager, task workers)?
- [ ] Metadata storage and caching layer present?
- [ ] Completion queue and handler for async transcoding notification?
- [ ] Pre-signed URL pattern for secure uploads?
- [ ] Multiple streaming protocol support discussed?
- [ ] CDN cost optimization strategies addressed?

### Correctness
- [ ] Video bytes never flow through API servers during streaming (CDN serves directly)?
- [ ] Upload and metadata update happen in parallel (not sequentially)?
- [ ] Transcoding outputs multiple resolutions and codecs?
- [ ] DAG model allows flexible, configurable processing pipelines?
- [ ] Resource manager uses priority queues for task scheduling?
- [ ] Temporary storage is freed after processing completes?

### Scalability
- [ ] API servers are stateless and horizontally scalable?
- [ ] Metadata DB is sharded and replicated?
- [ ] Upload centers placed in multiple geographic regions?
- [ ] Message queues decouple pipeline stages for independent scaling?
- [ ] Task workers can be scaled per task type (more encoders, fewer watermark workers)?
- [ ] CDN provides global edge caching?

### Reliability
- [ ] GOP-based upload enables resumable uploads on failure?
- [ ] Every pipeline component has an error recovery strategy?
- [ ] Metadata cache is replicated (one node down, others serve)?
- [ ] Metadata DB has master-slave failover?
- [ ] Preprocessor caches data in temporary storage for retry on encoding failure?
- [ ] Completion queue ensures transcoding status is not lost?

## COMPONENT AUDIT TABLE
| Component | Must Have? | Purpose | Missing = What Breaks |
|-----------|-----------|---------|----------------------|
| CDN | Yes | Serve videos from edge servers with low latency | All video traffic hits origin servers; global latency spikes; massive bandwidth costs |
| Original storage (blob) | Yes | Store raw uploaded videos | No durable storage for source video; can't re-transcode |
| Transcoded storage (blob) | Yes | Store encoded video files | Must re-encode on every request; no CDN population |
| Transcoding pipeline | Yes | Convert video to multiple formats/resolutions | Single format only; incompatible with many devices |
| Metadata DB | Yes | Store video metadata | No way to look up video info, search, or recommend |
| Metadata cache | Yes | Speed up metadata reads | High DB load; slow video page loads |
| Load balancer | Yes | Distribute API traffic | Single API server = SPOF; uneven load |
| Completion queue | Yes | Async notification of transcoding completion | Polling for completion; tight coupling; lost status updates |
| Completion handler | Yes | Update metadata when transcoding finishes | Metadata never reflects transcoded status; videos appear stuck |
| Preprocessor | Yes | Split video by GOP, generate DAG, cache segments | No parallel encoding; no configurable pipeline; no retry data |
| DAG scheduler | Yes | Stage-based task scheduling for the pipeline | No parallelism in encoding tasks; sequential bottleneck |
| Resource manager | Yes | Efficient worker allocation | No priority scheduling; suboptimal worker utilization |
| Task workers | Yes | Execute encoding, thumbnail, watermark, merge tasks | No video processing happens |
| Temporary storage | Yes | Store intermediate processing data | No retry capability; data lost between stages |
| Message queues (between pipeline stages) | Recommended | Decouple pipeline stages for parallelism | Tight coupling; sequential processing; modules block each other |
| Pre-signed URL mechanism | Recommended | Secure direct-to-storage uploads | Video bytes flow through API servers (wasteful); or insecure uploads |

## TRADEOFF EVALUATION
| Decision | Option A | Option B | Choose A When | Choose B When |
|----------|----------|----------|---------------|---------------|
| Video serving | CDN only | CDN + origin video servers | Small catalog, all content popular | Long-tail distribution; need cost optimization |
| Upload mechanism | Through API servers | Pre-signed URL direct to blob storage | Very small files; simple architecture | Large video files; need to offload API servers |
| Video splitting | Client-side GOP split | Server-side GOP split | Modern clients with processing power | Old devices/browsers that can't split |
| Encoding strategy | Encode all resolutions upfront | Encode popular resolutions upfront, others on-demand | High-traffic content; latency-sensitive | Long-tail content; cost-sensitive |
| CDN infrastructure | Third-party CDN (CloudFront, Akamai) | Build your own CDN + ISP partnerships | Most companies; faster time to market | Netflix/YouTube scale; long-term cost savings |
| Pipeline coupling | Direct module-to-module calls | Message queues between stages | Very low latency requirements; simple pipeline | Need parallelism; independent scaling; fault tolerance |
| Transcoding pipeline | Fixed pipeline | DAG-based configurable pipeline | All videos processed identically | Different creators need different processing (watermark, thumbnails, etc.) |
| Content protection | No DRM | DRM + AES + watermarking | Open/free content platform | Paid content; copyright-sensitive platform |

## RED FLAGS
| Flag | Severity | Why It's Wrong | What to Do Instead |
|------|----------|----------------|-------------------|
| Video streaming goes through API servers instead of CDN | Critical | API servers become bottleneck; massive bandwidth waste; high latency | Stream directly from CDN edge servers |
| No video transcoding -- serving original uploaded format only | Critical | Incompatible with many devices; wastes bandwidth for mobile users | Transcode to multiple resolutions and codecs |
| Synchronous transcoding during upload (user waits) | High | Transcoding takes minutes to hours; user blocked | Async pipeline with completion queue notification |
| Single encoding pipeline with no parallelism | High | Extremely slow processing; wastes compute | DAG model with parallel stages and message queues |
| No pre-signed URL -- video uploaded through API server | Medium | API server bandwidth wasted on large binary transfers | Pre-signed URL for direct-to-storage upload |
| All videos served from CDN regardless of popularity | Medium | Massive CDN costs for rarely-watched content | CDN for popular videos; origin servers for long-tail |
| No resumable upload mechanism | Medium | Large video uploads fail completely on network interruption | GOP-based chunked upload with retry per chunk |
| Metadata and video stored/served through same system | Medium | Mixing concerns; can't optimize each independently | Separate blob storage for video; relational/NoSQL for metadata |
| No completion queue for transcoding status | Medium | Tight coupling; polling waste; lost status | Async completion queue + handler pattern |

## COMMON MISTAKES
| Mistake | Why People Make It | Reality |
|---------|-------------------|---------|
| Trying to build blob storage or CDN from scratch in the interview | Feels thorough | Unrealistic; even Netflix and Facebook use cloud services; mention the technology, explain the choice |
| Designing only the upload flow, ignoring streaming | Upload seems harder | Interviewer cares about both flows; streaming via CDN is a key architectural decision |
| Ignoring CDN costs | Treating CDN as "free" infrastructure | CDN is the single largest cost (~$150K/day at 5M DAU); cost optimization is critical |
| Not discussing error handling | Focused on happy path | Large-scale systems must handle errors gracefully; every component needs a recovery strategy |
| Forgetting about video metadata as a separate concern | Lumping everything together | Metadata needs its own DB, cache, and update flow -- separate from video binary |
| Not mentioning streaming protocols | Assuming playback "just works" | Different protocols (HLS, DASH) support different encodings and devices; important design choice |
| Designing a monolithic encoding pipeline | Seems simpler | Need DAG model for flexibility; different videos need different processing |

## SCALING TRIGGERS
| Current State | Bottleneck Signal | Add This | Result |
|---------------|-------------------|----------|--------|
| Single API server | Request failures under load | Load balancer + multiple stateless API servers | Horizontal scaling of API tier |
| Single metadata DB | Read latency >200ms | Read replicas + metadata cache (Redis) | Read load distributed; sub-ms cache hits |
| Single metadata DB | Write throughput maxed | Database sharding | Write load distributed across shards |
| All video from one CDN region | High latency for distant users | Multi-region CDN edge servers | Low-latency global video delivery |
| Sequential encoding pipeline | Encoding backlog growing | Message queues between stages + parallel workers | Higher throughput; stages scale independently |
| Single upload center | Slow uploads for international users | Multiple geo-distributed upload centers | Upload to nearest center; reduced latency |
| All videos on CDN | CDN bill growing unsustainably | CDN for popular + origin servers for long-tail | Significant cost reduction |
| Fixed encoding pipeline | Different creators need different processing | DAG-based configurable pipeline | Flexible per-video processing |
| Whole-file upload | Upload failures lose all progress | GOP-based chunked upload | Resumable uploads; faster retry |

## FAILURE MODE ANALYSIS
| What Fails | Cascade Effect | Detection | Recovery |
|------------|---------------|-----------|----------|
| Upload error | Video not stored; user frustrated | Upload timeout or error response | Retry a few times; resumable upload via GOP chunks |
| Split video error (old client) | Video not properly segmented for encoding | Client reports inability to split | Server-side splitting fallback (preprocessor handles GOP alignment) |
| Transcoding error | Video not available in target format | Transcoding task returns error | Retry the transcoding task |
| Preprocessor error | DAG not generated; encoding can't start | Task monitoring; error logs | Regenerate DAG diagram |
| DAG scheduler error | Tasks not scheduled; encoding stalls | Task queue monitoring | Reschedule the task |
| Resource manager queue down | No task assignment possible | Queue health checks | Use a queue replica |
| Task worker down | Assigned task not completed | Heartbeat monitoring; running queue timeout | Retry the task on a new worker |
| API server down | User requests fail | Health checks; load balancer detection | Stateless servers -- requests redirect to other API servers |
| Metadata cache server down | Increased DB load; slower reads | Cache hit rate monitoring | Access other replicated cache nodes; bring up replacement |
| Metadata DB master down | No writes possible | Replication lag monitoring; heartbeat | Promote a slave to master |
| Metadata DB slave down | Reduced read capacity | Health checks | Use another slave; bring up replacement server |
| CDN edge server down | Videos unavailable in that region | CDN health monitoring | CDN provider handles failover to next nearest edge |
| Completion queue failure | Transcoding status not propagated | Queue depth monitoring | Replicated queue; replay from checkpoint |

## ESTIMATION TEMPLATE
| Metric | Assumption | Calculation | Result |
|--------|-----------|-------------|--------|
| DAU | Given | -- | 5 million |
| Videos watched per day | 5 per user per day | 5M * 5 | 25 million video views/day |
| Upload ratio | 10% of users upload 1 video/day | 5M * 10% | 500,000 uploads/day |
| Average video size | Given | -- | 300 MB |
| Daily storage needed | 500K uploads * 300 MB | 500,000 * 300 MB | 150 TB/day |
| CDN cost per day | 5M * 5 videos * 0.3 GB * $0.02/GB | 25M * 0.3 * 0.02 | $150,000/day |

## TERMINOLOGY
| Term | Definition |
|------|-----------|
| BLOB (Binary Large Object) | A collection of binary data stored as a single entity in a database management system |
| Transcoding (Video Encoding) | The process of converting a video format to other formats (MPEG, HLS, etc.) for different devices and bandwidth capabilities |
| Bitrate | The rate at which bits are processed over time; higher bitrate = higher quality but more bandwidth |
| Container | The file format that holds the video, audio, and metadata (e.g., .avi, .mov, .mp4) |
| Codec | Compression/decompression algorithm to reduce video size while preserving quality (e.g., H.264, VP9, HEVC) |
| GOP (Group of Pictures) | A group/chunk of frames arranged in a specific order; an independently playable unit, usually a few seconds long |
| DAG (Directed Acyclic Graph) | A programming model defining tasks in stages for sequential or parallel execution |
| Streaming | Device continuously receives video streams from remote source, loading a little bit at a time (vs. downloading entire file) |
| MPEG-DASH | Moving Picture Experts Group -- Dynamic Adaptive Streaming over HTTP |
| HLS | HTTP Live Streaming (Apple's streaming protocol) |
| Pre-signed URL | A URL granting temporary access permission to upload to a specific storage location (e.g., S3 pre-signed URL, Azure Shared Access Signature) |
| DRM (Digital Rights Management) | Systems to protect copyrighted video content (Apple FairPlay, Google Widevine, Microsoft PlayReady) |
| Long-tail distribution | A pattern where a few videos are accessed frequently but many others have few or no viewers |
| Completion queue | A message queue storing information about video transcoding completion events |
| Resource manager | Component managing task queue, worker queue, running queue, and task scheduler for encoding pipeline |

## RATIONALIZATION COUNTERS
| Excuse | Reality |
|--------|---------|
| "We don't need a CDN, our servers can handle video streaming" | CDN is non-negotiable at scale; without it, origin servers become bottleneck, latency spikes globally, and bandwidth costs explode |
| "We can transcode to just one resolution" | Users have different devices and bandwidths; a single resolution means poor experience for many users and wasted bandwidth for others |
| "Let's build our own blob storage and CDN" | Even Netflix and Facebook don't do this entirely; in an interview, choosing the right technology matters more than building from scratch |
| "Video metadata can be stored alongside the video file" | Metadata has completely different access patterns (high read, structured queries) vs. video binary (large sequential reads); separate storage is essential |
| "We don't need to discuss costs" | CDN costs $150K/day at 5M DAU; cost optimization is a critical design concern that shows maturity |
| "Error handling isn't important for the interview" | Every component can fail; interviewers expect error handling discussion for each: upload retry, transcoding retry, DAG regeneration, queue replicas, DB failover |
| "Sequential processing pipeline is fine" | At scale, sequential processing creates massive backlogs; message queues between stages enable parallelism and independent scaling |
| "GOP splitting is unnecessary complexity" | Without it, a failed upload of a large video must restart from zero; GOP splitting enables resumable uploads and parallel encoding |

## SKILL CHAIN

### TRIGGERS (When to invoke this chapter's knowledge)
Invoke this when:
- [ ] User asks about designing a video sharing/streaming platform (YouTube, Netflix, TikTok, Hulu, Vimeo)
- [ ] System requires large file upload with asynchronous post-processing
- [ ] Design needs video transcoding/encoding pipeline
- [ ] System must serve video content at global scale
- [ ] Discussion involves CDN cost optimization for media delivery
- [ ] Design involves a DAG-based processing pipeline for media files

### PRODUCES (What state exists after applying)
After applying this:
- State: Complete video platform architecture with upload flow, streaming flow, and transcoding pipeline
- Artifacts: Component map (client, CDN, API servers, blob storage, metadata DB/cache, transcoding pipeline); data flow diagrams for upload and streaming; DAG model for video processing; resource manager design; cost and error handling strategies

### NEXT CAPABILITY NEEDED
| If | Then Need | Because |
|----|-----------|---------|
| System needs content recommendation | Recommendation system design (ML pipeline, collaborative filtering) | YouTube's core value is personalized video discovery |
| System needs real-time comments/chat during video | Real-time messaging / WebSocket design | Live interaction requires persistent connections |
| System needs live streaming | Live streaming architecture (lower latency, different encoding, real-time error handling) | Live streaming has fundamentally different latency and parallelism requirements |
| System needs content moderation at scale | Content moderation pipeline (ML classification, human review queue) | Video takedowns for copyright/illegal content require automated + manual detection |
| System needs monetization (ads) | Ad serving system design | Ad insertion during video playback requires its own pipeline and auction system |
| System needs search functionality | Search system design (inverted index, ranking) | Finding videos by title, description, tags requires full-text search infrastructure |
| CDN costs need further reduction | Custom CDN + ISP partnership architecture | At massive scale, building your own CDN and partnering with ISPs reduces costs significantly |

## CSO KEYWORDS
youtube, video streaming, video upload, video sharing, netflix, hulu, video platform, video transcoding, video encoding, CDN, content delivery network, blob storage, DAG, directed acyclic graph, GOP, group of pictures, streaming protocol, HLS, MPEG-DASH, pre-signed URL, video pipeline, media processing, bitrate, codec, H.264, VP9, HEVC, adaptive bitrate, video resolution, thumbnail generation, watermark, completion queue, resource manager, task workers, video metadata, transcoded storage, original storage, resumable upload, chunked upload, DRM, digital rights management, video content protection, long-tail distribution, CDN cost optimization, video encoding pipeline, preprocessor, DAG scheduler
