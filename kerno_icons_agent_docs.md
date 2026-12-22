# Kerno Icons — AI Agent Integration Guide

This document is a complete reference for AI coding agents integrating **Kerno Icons** into web apps, mobile interfaces, or design systems. Every icon ID, category, rendering mode, and export option listed here is verified directly from the Kerno Icons library source (`kerno-icons-clean.html`).

## Quick Facts

- **Total icons**: 265
- **Categories**: 20
- **Solid (`.s`) variants**: 181
- **Handcrafted SF Style (`hierarchical`) overrides**: 60 (remaining icons synthesize hierarchical depth automatically)
- **Optical grid**: `24 × 24` (`viewBox="0 0 24 24"`)
- **Geometry**: Continuous-curvature squircles, rounded stroke caps & joins (`stroke-linecap="round"`, `stroke-linejoin="round"`), and `fill-rule="evenodd"` negative-space cutouts.
- **Default stroke width**: `1.75` (adjustable between `1` and `2.5`)
- **Default color**: `currentColor` (inherits parent CSS `color`; custom hex overrides replace `currentColor` during export)

## Rendering Modes

| Mode | Value | Best For | Behavior |
| --- | --- | --- | --- |
| **SF Style** | `'hierarchical'` (default) | iOS-style interfaces, cards, empty states, feature rows | Layers translucent secondary fills (`fill-opacity="0.24–0.28"`) beneath crisp primary strokes/glyphs. |
| **Solid** | `'solid'` | Active nav tabs, selected states, compact badges | Renders filled silhouettes with `fill-rule="evenodd"` cutouts. Falls back to `outline` if an icon lacks a solid variant. |
| **Outline** | `'outline'` | Toolbars, menus, dense tables, inline text actions | Renders uniform rounded strokes using `stroke="currentColor"` and `stroke-width`. |

## Customization Options

- **Color (Any Hex)**: Inherits `currentColor` by default. Pass any 3- or 6-digit hex through `applyExportColor(svg, color)` to hardcode it on export.
- **Strokes On / Off (`showStrokes`)**: Pass `showStrokes: false` (via `applyStrokeToggle(svg, false)`) to strip strokes (`stroke="none"`, remove `stroke-width`). Use `hierarchical` or `solid` mode when strokes are off.
- **Size & Stroke Weight**: Sizes `16`, `20`, `24`, `28`, `32`, or `48–128`; stroke widths `1.5`, `1.75` (default), `2.0`, `2.25`.

## Usage Patterns

```js
const icon = ICON_MAP['bell'];

const svg = renderSvg(icon, {
  size: 24,
  strokeWidth: 1.75,
  variant: 'hierarchical', // 'hierarchical' | 'solid' | 'outline'
  showStrokes: true,       // false strips all strokes
  className: 'nav-icon',
  ariaHidden: true
});

const exportSvg = applyStrokeToggle(
  applyExportColor(
    buildExportSvg(icon, { size: 24, strokeWidth: 1.75, variant: 'solid', pretty: true }),
    '#0a84ff'
  ),
  true
);
```

### React / JSX Attribute Conversion
`fill-rule` → `fillRule`, `fill-opacity` → `fillOpacity`, `stroke-width` → `strokeWidth`, `stroke-linecap` → `strokeLinecap`, `stroke-linejoin` → `strokeLinejoin`, `stroke-opacity` → `strokeOpacity`. Keep `aria-hidden="true"` on decorative icons and put `aria-label` on standalone icon buttons.

## Complete Icon Catalog (265 Icons)

### General (`general` — 16 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `home` | Home | Yes | Handcrafted | house main start index residence |
| `search` | Search | Yes | Handcrafted | find magnifying glass lookup zoom query |
| `settings` | Settings | Yes | Handcrafted | gear cog preferences config options system |
| `sparkles` | Sparkles | Yes | Handcrafted | ai magic shine stars smart generate assistant |
| `filter` | Filter | Yes | Auto | funnel sort refine sieve narrow |
| `grid` | Grid | Yes | Handcrafted | apps layout tiles blocks gallery square matrix |
| `list` | List | No | Auto | rows items bullets outline tasks |
| `dashboard` | Dashboard | Yes | Auto | bento layout widgets overview panels |
| `bookmark` | Bookmark | Yes | Handcrafted | save ribbon mark favorite later |
| `pin` | Pin | Yes | Auto | tack pushpin attach stick keep anchor |
| `flag` | Flag | Yes | Auto | report banner mark milestone goal |
| `tag` | Tag | Yes | Auto | label price category badge metadata |
| `wrench` | Wrench | Yes | Auto | tool fix repair settings maintenance spanner |
| `paperclip` | Paperclip | No | Auto | attach file clip email upload document |
| `qr-code` | QR Code | Yes | Auto | scan barcode matrix square pay link |
| `hammer` | Hammer | Yes | Auto | build construct tool nail repair workshop |

### Navigation (`navigation` — 13 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `compass` | Compass | Yes | Handcrafted | explore direction safari navigate discover |
| `map` | Map | Yes | Auto | atlas fold location terrain geography |
| `map-pin` | Map Pin | Yes | Handcrafted | location marker place gps address destination |
| `locate` | Locate | Yes | Auto | gps target crosshair current position |
| `route` | Route | Yes | Auto | directions path trip journey wayfinding |
| `navigation-arrow` | Navigate | Yes | Auto | cursor gps pointer heading travel |
| `globe` | Globe | No | Auto | world earth web international language region |
| `menu` | Menu | No | Auto | hamburger lines drawer nav list |
| `sidebar` | Sidebar | Yes | Auto | panel layout split drawer left rail |
| `external-link` | External Link | No | Auto | open new tab launch out arrow popout |
| `signpost` | Signpost | Yes | Auto | direction road sign guide trail wayfinding |
| `crosshair` | Crosshair | No | Auto | aim center target focus gps retical |
| `waypoints` | Waypoints | Yes | Auto | nodes path journey stops map route |

### Interface (`interface` — 17 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `plus` | Plus | No | Auto | add new create insert increase |
| `minus` | Minus | No | Auto | remove subtract decrease dash line |
| `close` | Close | No | Auto | x cancel dismiss exit clear delete |
| `check` | Check | No | Auto | done ok tick confirm success accept |
| `more-horizontal` | More | Yes | Auto | ellipsis dots menu options overflow |
| `more-vertical` | More Vertical | Yes | Auto | kebab dots menu options overflow vertical |
| `eye` | Eye | Yes | Auto | view show visible preview watch |
| `eye-off` | Eye Off | No | Auto | hide invisible private conceal masked |
| `maximize` | Maximize | No | Auto | expand fullscreen enlarge resize |
| `minimize` | Minimize | No | Auto | collapse shrink exit fullscreen reduce |
| `toggle-left` | Toggle Off | Yes | Auto | switch off disable control boolean |
| `toggle-right` | Toggle On | Yes | Auto | switch on enable active control boolean |
| `panel-right` | Panel Right | Yes | Auto | layout sidebar inspector drawer right |
| `panel-bottom` | Panel Bottom | Yes | Auto | layout console drawer bottom split |
| `layout-list` | Layout List | Yes | Auto | rows cards stack feed ui list |
| `zoom-in` | Zoom In | Yes | Auto | magnify enlarge plus scale search |
| `zoom-out` | Zoom Out | Yes | Auto | shrink reduce minus scale search |

### Arrows & Directions (`arrows` — 17 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `arrow-up` | Arrow Up | No | Auto | north top up direction ascend |
| `arrow-down` | Arrow Down | No | Auto | south bottom down direction descend |
| `arrow-left` | Arrow Left | No | Auto | back west previous return direction |
| `arrow-right` | Arrow Right | No | Auto | next forward east continue direction |
| `arrow-up-right` | Arrow Up Right | No | Auto | diagonal ne outbound redirect launch |
| `chevron-up` | Chevron Up | No | Auto | collapse caret arrow up angle |
| `chevron-down` | Chevron Down | No | Auto | expand dropdown caret arrow down angle |
| `chevron-left` | Chevron Left | No | Auto | back previous caret arrow left angle |
| `chevron-right` | Chevron Right | No | Auto | next forward caret arrow right angle |
| `swap-vertical` | Swap Vertical | No | Auto | sort reorder transfer up down arrows |
| `swap-horizontal` | Swap Horizontal | No | Auto | exchange trade compare left right arrows |
| `refresh` | Refresh | No | Auto | reload sync cycle retry update rotate |
| `corner-down-left` | Return Arrow | No | Auto | enter return reply back turn arrow |
| `corner-up-right` | Forward Turn | No | Auto | redirect branch corner right up arrow |
| `move` | Move | No | Auto | drag pan relocate four arrows reorder |
| `undo` | Undo | No | Auto | revert back history step arrow |
| `redo` | Redo | No | Auto | forward repeat history step arrow |

### Communication (`communication` — 13 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `mail` | Mail | Yes | Handcrafted | email message inbox letter envelope |
| `mail-open` | Mail Open | Yes | Auto | read email letter opened inbox |
| `message` | Message | Yes | Handcrafted | chat bubble comment sms reply conversation |
| `message-dots` | Typing | Yes | Handcrafted | chat typing comment dots sms bubble |
| `send` | Send | Yes | Auto | paper plane submit deliver message forward |
| `phone` | Phone | Yes | Handcrafted | call handset telephone contact dial voice |
| `bell` | Bell | Yes | Handcrafted | notification alert alarm ring reminder |
| `bell-off` | Bell Off | No | Auto | mute notifications silent quiet dnd |
| `at-sign` | At Sign | No | Auto | mention handle email address tag |
| `inbox` | Inbox | Yes | Auto | tray messages received mail box |
| `phone-call` | Phone Call | No | Auto | ringing active call voice telephone |
| `phone-off` | Phone Off | No | Auto | hangup mute call disconnect end |
| `voicemail` | Voicemail | No | Auto | tape message audio phone inbox |

### Social (`social` — 11 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `heart` | Heart | Yes | Handcrafted | like love favorite wishlist appreciation |
| `star` | Star | Yes | Handcrafted | rating favorite featured bookmark highlight |
| `thumbs-up` | Thumbs Up | Yes | Auto | like approve agree vote positive |
| `share` | Share | No | Auto | export ios upload forward send link |
| `share-nodes` | Share Nodes | Yes | Auto | network connect graph social distribute |
| `repeat` | Repost | No | Auto | retweet loop cycle repeat social echo |
| `award` | Award | Yes | Auto | badge ribbon medal achievement prize winner |
| `verified` | Verified | Yes | Auto | badge seal check official trusted authentic |
| `thumbs-down` | Thumbs Down | Yes | Auto | dislike reject vote negative feedback |
| `trophy` | Trophy | Yes | Auto | cup winner champion award prize rank |
| `megaphone` | Megaphone | Yes | Auto | announce broadcast news promo speaker |

### Media & Playback (`media` — 18 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `play` | Play | Yes | Handcrafted | start video audio triangle run resume |
| `pause` | Pause | Yes | Auto | hold wait stop break bars media |
| `stop` | Stop | Yes | Auto | square end halt media cease |
| `skip-back` | Skip Back | Yes | Auto | previous track rewind last media |
| `skip-forward` | Skip Forward | Yes | Auto | next track fast forward media |
| `volume` | Volume | Yes | Handcrafted | speaker sound audio loud level |
| `volume-off` | Mute | Yes | Auto | speaker silent sound off quiet audio |
| `music` | Music | Yes | Handcrafted | song note audio track melody sound |
| `mic` | Microphone | Yes | Handcrafted | record voice audio podcast dictate |
| `camera` | Camera | Yes | Handcrafted | photo lens picture shutter capture snapshot |
| `video` | Video | Yes | Auto | film movie camcorder meeting stream record |
| `image` | Image | Yes | Auto | photo gallery picture landscape mountains |
| `shuffle` | Shuffle | No | Auto | random mix playlist swap order |
| `airplay` | Airplay | Yes | Auto | cast stream mirror screen wireless tv |
| `radio` | Radio | No | Auto | broadcast live podcast signal stream wave |
| `film` | Film | No | Auto | movie cinema reel clip strip video |
| `disc` | Disc | Yes | Auto | cd vinyl album record music spin |
| `tv` | TV | Yes | Auto | television screen stream broadcast show |

### Files & Folders (`files` — 14 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `folder` | Folder | Yes | Handcrafted | directory collection group files project |
| `folder-open` | Folder Open | Yes | Auto | directory open browse files expand |
| `folder-plus` | New Folder | Yes | Auto | create directory add folder group |
| `file` | File | Yes | Auto | document page blank paper sheet |
| `file-text` | Document | Yes | Handcrafted | notes article page lines text report |
| `copy` | Copy | Yes | Auto | duplicate clone clipboard sheets |
| `clipboard` | Clipboard | Yes | Auto | paste board memo tasks copy |
| `trash` | Trash | Yes | Handcrafted | delete bin remove discard garbage |
| `download` | Download | No | Auto | save arrow down export fetch install |
| `upload` | Upload | No | Auto | export arrow up send publish import |
| `file-plus` | New File | Yes | Auto | create add document page blank |
| `file-check` | File Check | Yes | Auto | approved verified document done complete |
| `file-code` | File Code | Yes | Auto | script source code json html file |
| `folder-check` | Folder Check | Yes | Auto | directory verified done sync complete |

### Devices & Hardware (`devices` — 15 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `smartphone` | Smartphone | Yes | Handcrafted | phone mobile iphone android device handset |
| `tablet` | Tablet | Yes | Auto | ipad slate screen mobile device |
| `laptop` | Laptop | Yes | Handcrafted | computer macbook notebook pc workstation |
| `monitor` | Monitor | Yes | Handcrafted | display screen desktop imac tv |
| `watch` | Watch | Yes | Auto | smartwatch wearable wrist time apple |
| `headphones` | Headphones | Yes | Handcrafted | audio headset music listen airpods ears |
| `keyboard` | Keyboard | No | Auto | typing input keys hardware desk |
| `cpu` | CPU | Yes | Auto | processor chip silicon hardware compute core |
| `battery` | Battery | Yes | Handcrafted | power energy charge cell level |
| `printer` | Printer | No | Auto | print paper output office hardware |
| `speaker` | Speaker | Yes | Auto | subwoofer audio driver sound hi-fi box |
| `mouse` | Mouse | Yes | Auto | cursor click scroll input hardware |
| `gamepad` | Gamepad | Yes | Auto | controller gaming playstation xbox console |
| `usb` | USB | No | Auto | plug cable flash drive connect port |
| `webcam` | Webcam | Yes | Auto | camera video call stream conference lens |

### System Controls (`system` — 14 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `wifi` | Wi-Fi | No | Handcrafted | wireless internet network signal connection |
| `bluetooth` | Bluetooth | No | Auto | wireless pair device audio sync |
| `sliders` | Sliders | Yes | Auto | adjust tune equalizer controls filter settings |
| `sun-control` | Brightness | Yes | Handcrafted | display light screen sun luminance |
| `moon` | Dark Mode | Yes | Handcrafted | night sleep theme crescent dim |
| `power` | Power | No | Auto | shutdown boot restart standby button |
| `signal` | Signal | No | Auto | cellular bars reception mobile network 5g |
| `airplane` | Airplane | No | Auto | flight mode travel offline jet plane |
| `flashlight` | Flashlight | Yes | Auto | torch beam light lamp utility |
| `focus-mode` | Focus | Yes | Auto | zen concentrate do not disturb target |
| `command` | Command | No | Auto | shortcut mac key control loop clover |
| `battery-charging` | Charging | Yes | Auto | battery power bolt fast charge energy |
| `wifi-off` | Wi-Fi Off | No | Auto | offline disconnected no internet signal |
| `cast` | Cast | No | Auto | chromecast screen stream wireless mirror |

### Security & Privacy (`security` — 11 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `lock` | Lock | Yes | Handcrafted | padlock private secure password encrypted |
| `unlock` | Unlock | Yes | Handcrafted | open padlock access insecure unencrypted |
| `shield` | Shield | Yes | Handcrafted | protect defense guard security privacy |
| `shield-check` | Shield Check | Yes | Handcrafted | verified protected safe antivirus security |
| `shield-alert` | Shield Alert | Yes | Handcrafted | warning risk threat breach security |
| `key` | Key | Yes | Auto | password login passkey credential secret access |
| `fingerprint` | Fingerprint | No | Auto | biometric touch id identity scan auth |
| `scan` | Face Scan | No | Auto | face id biometric verify qr scan |
| `incognito` | Private Mode | Yes | Auto | incognito stealth anonymous privacy hat glasses |
| `key-round` | Key Round | Yes | Auto | password token secret login security |
| `lock-check` | Verified Lock | Yes | Auto | secure verified safe encrypted ssl |

### Editing & Creativity (`editing` — 14 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `edit` | Edit | Yes | Auto | pencil write compose modify rename update |
| `brush` | Brush | Yes | Auto | paint draw art style design creative |
| `palette` | Palette | Yes | Auto | color swatch theme paint art design |
| `layers` | Layers | Yes | Auto | stack z-index overlay levels design |
| `crop` | Crop | No | Auto | trim cut resize aspect ratio frame |
| `scissors` | Scissors | Yes | Auto | cut trim split snip clip |
| `type` | Type | No | Auto | text font typography letter a capital |
| `wand` | Magic Wand | No | Auto | auto enhance smart tool wizard retouch |
| `eyedropper` | Eyedropper | Yes | Auto | color picker sample pipette hex |
| `pen-tool` | Pen Tool | Yes | Auto | vector bezier anchor path nib design |
| `align-left` | Align Left | No | Auto | text paragraph format justify flush left |
| `align-center` | Align Center | No | Auto | text paragraph format center middle |
| `align-right` | Align Right | No | Auto | text paragraph format right flush |
| `eraser` | Eraser | No | Auto | clear delete remove wipe draw rubber |

### Development (`development` — 14 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `code` | Code | No | Auto | brackets html xml programming dev syntax |
| `terminal` | Terminal | Yes | Auto | console cli shell prompt bash command |
| `git-branch` | Git Branch | Yes | Auto | fork version control source repo |
| `git-merge` | Git Merge | Yes | Auto | combine pull request pr branch |
| `git-commit` | Git Commit | Yes | Auto | snapshot revision hash push checkpoint |
| `braces` | Braces | No | Auto | json object curly brackets api data code |
| `bug` | Bug | Yes | Auto | issue error debug defect insect report |
| `database` | Database | No | Auto | sql storage table cylinder data server |
| `server` | Server | Yes | Auto | rack host backend api machine node |
| `webhook` | Webhook | No | Auto | event integration hook api trigger callback |
| `box` | Package | Yes | Auto | cube crate npm library module shipping |
| `git-pull-request` | Pull Request | Yes | Auto | pr merge review git diff github |
| `brackets` | Brackets | No | Auto | array code square brackets syntax json |
| `activity` | Activity | No | Auto | pulse monitor stats analytics health live |

### Cloud & Storage (`cloud` — 9 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `cloud` | Cloud | Yes | Handcrafted | sync online remote weather sky storage |
| `cloud-upload` | Cloud Upload | Yes | Handcrafted | backup save sync send online |
| `cloud-download` | Cloud Download | Yes | Handcrafted | restore pull fetch offline download |
| `cloud-off` | Cloud Off | No | Auto | offline disconnected no sync error |
| `hard-drive` | Hard Drive | Yes | Auto | disk ssd storage backup volume local |
| `archive` | Archive | Yes | Auto | box store hide backup warehouse |
| `link` | Link | No | Auto | url chain hypertext connect reference |
| `sync` | Sync | No | Auto | refresh cycle cloud update backup arrows |
| `cloud-check` | Cloud Synced | Yes | Auto | backup saved verified synced online |

### Shopping & Payments (`shopping` — 11 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `shopping-bag` | Bag | Yes | Auto | store buy shop tote purchase retail |
| `shopping-cart` | Cart | Yes | Auto | basket checkout ecommerce buy order |
| `credit-card` | Credit Card | Yes | Handcrafted | payment debit visa finance checkout bank |
| `wallet` | Wallet | Yes | Auto | money purse cash pay cards pocket |
| `receipt` | Receipt | Yes | Auto | invoice bill order summary ticket expense |
| `percent` | Percent | Yes | Auto | discount sale offer coupon rate deal |
| `gift` | Gift | Yes | Handcrafted | present reward box ribbon birthday bonus |
| `store` | Store | No | Auto | shop market boutique storefront retail |
| `coins` | Coins | No | Auto | money currency wealth crypto cash finance |
| `ticket` | Ticket | Yes | Auto | pass coupon voucher event admit stub |
| `banknote` | Cash | Yes | Auto | money dollar bill currency pay finance |

### Weather & Nature (`weather` — 12 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `sun` | Sun | Yes | Handcrafted | daylight clear sunny solar weather bright |
| `cloud-rain` | Cloud Rain | Yes | Handcrafted | weather shower drizzle drops storm wet |
| `cloud-snow` | Cloud Snow | Yes | Auto | winter cold ice flurry weather freeze |
| `cloud-bolt` | Thunderstorm | Yes | Handcrafted | lightning storm electric weather flash |
| `wind` | Wind | No | Auto | breeze air blow weather flow gust |
| `droplet` | Droplet | Yes | Handcrafted | water liquid humidity rain tear drop |
| `flame` | Flame | Yes | Handcrafted | fire hot streak trending burn energy |
| `leaf` | Leaf | Yes | Auto | nature eco plant organic sustainability |
| `thermometer` | Thermometer | Yes | Auto | temperature heat cold climate fever weather |
| `sunrise` | Sunrise | No | Auto | morning dawn horizon sun daybreak |
| `cloud-fog` | Fog | No | Auto | mist haze overcast weather cloud lines |
| `rainbow` | Rainbow | No | Auto | arc sky color spectrum weather sun |

### Time & Calendar (`time` — 11 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `clock` | Clock | Yes | Handcrafted | time hour minute schedule duration |
| `alarm` | Alarm | Yes | Handcrafted | wakeup alert clock ring timer reminder |
| `timer` | Timer | Yes | Auto | countdown duration stopwatch interval tempo |
| `stopwatch` | Stopwatch | Yes | Auto | speed track lap chronometer sport time |
| `hourglass` | Hourglass | Yes | Auto | sand wait loading progress pending time |
| `calendar` | Calendar | Yes | Handcrafted | date schedule event month planner day |
| `calendar-check` | Calendar Check | Yes | Handcrafted | booked scheduled event confirm date done |
| `history` | History | No | Auto | recent past log activity backup clock |
| `sunset` | Sunset | No | Auto | dusk evening horizon sun twilight |
| `calendar-plus` | Add Event | Yes | Auto | schedule new date meeting invite |
| `calendar-x` | Cancel Event | Yes | Auto | remove delete schedule clear date |

### People & Profiles (`people` — 11 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `user` | User | Yes | Handcrafted | person profile avatar account member |
| `user-plus` | User Plus | Yes | Auto | add member invite signup follow person |
| `user-check` | User Check | Yes | Auto | verified person approve member follow done |
| `users` | Users | Yes | Auto | group team people community members audience |
| `id-card` | ID Card | Yes | Auto | badge identity passport license member |
| `crown` | Crown | Yes | Handcrafted | king queen royal pro premium vip winner |
| `graduation` | Education | Yes | Auto | cap school degree student learn academy |
| `briefcase` | Briefcase | Yes | Auto | work job portfolio office business career |
| `smile` | Smile | Yes | Auto | face happy mood feedback reaction profile |
| `user-minus` | Remove User | Yes | Auto | unfollow remove delete member person |
| `user-x` | Block User | Yes | Auto | ban remove block member account |

### Symbols & Indicators (`symbols` — 13 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `info` | Info | Yes | Handcrafted | information about details help circle i |
| `help` | Help | No | Handcrafted | question mark support faq assist guide |
| `alert-circle` | Alert Circle | Yes | Handcrafted | warning error exclamation notice status |
| `alert-triangle` | Alert Triangle | Yes | Handcrafted | caution warning danger hazard exclamation |
| `bolt` | Bolt | Yes | Handcrafted | lightning fast flash power energy zap |
| `check-circle` | Check Circle | Yes | Handcrafted | success done complete verified approved ok |
| `x-circle` | Close Circle | Yes | Handcrafted | error cancel reject fail clear dismiss |
| `ban` | Ban | No | Auto | block forbid stop disabled prohibit cancel |
| `infinity` | Infinity | No | Auto | loop forever endless unlimited math |
| `target` | Target | Yes | Handcrafted | goal bullseye aim focus objective kpi |
| `check-square` | Check Box | Yes | Auto | todo done checkbox task select |
| `circle-dot` | Radio Dot | Yes | Auto | selected option record live status |
| `heart-pulse` | Health | No | Auto | fitness heartbeat pulse medical life |

### Miscellaneous (`misc` — 11 icons)

| ID | Name | Solid | SF Style | Keywords |
| --- | --- | --- | --- | --- |
| `rocket` | Rocket | Yes | Auto | launch startup ship space boost deploy fast |
| `anchor` | Anchor | No | Auto | ship marine port dock link hold |
| `umbrella` | Umbrella | Yes | Auto | rain shelter weather protect cover canopy |
| `coffee` | Coffee | Yes | Auto | cup tea drink cafe break mug hot |
| `book` | Book | Yes | Auto | read journal library docs manual guide |
| `lamp` | Lamp | Yes | Auto | lightbulb idea inspiration smart light bulb |
| `magnet` | Magnet | Yes | Auto | attract snap align pull physics pole |
| `puzzle` | Puzzle | Yes | Auto | plugin extension addon module piece game |
| `car` | Car | Yes | Auto | drive auto vehicle transport trip |
| `building` | Building | Yes | Auto | office city company architecture enterprise |
| `bookmark-check` | Saved | Yes | Auto | bookmark checked stored offline done |
