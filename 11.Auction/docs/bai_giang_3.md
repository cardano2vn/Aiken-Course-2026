<h1>Bài 11.3: Phân Tích Chuyên Sâu Tầng Off-Chain MeshJS (<code>offchain.ts</code>), Cơ Chế Dựng Giao Dịch &amp; Tích Hợp Frontend Next.js 16</h1>

<blockquote style="margin: 16px 0 24px 0;">
<h4>Mục tiêu bài học</h4>
<p>Hiểu rõ vai trò tầng Off-Chain trên Cardano EUTxO, làm chủ kỹ thuật chuẩn hóa Double-CBOR (khắc phục lỗi 3116), chuẩn hóa Plutus JSON CIP-57 với <code>safePlutusJson</code> (khắc phục lỗi <code>BigInt(undefined)</code>), quản trị Manual Execution Budget (tránh lỗi 3136), phân tích 5 hàm giao dịch trong <code>AuctionContract</code>, kiểm thử off-chain với <code>test_auction.ts</code> và tích hợp giao diện Next.js 16 trên Preprod Testnet.</p>
</blockquote>

<hr />

<h2>📋 Mục lục bài giảng</h2>
<ol>
<li><a href="#phan-1">Bức tranh Tầng Off-Chain trong Kiến trúc Web3 Cardano</a></li>
<li><a href="#phan-2">Cấu trúc Thư mục &amp; Phân tích Chi tiết Các Tệp Mã Nguồn Off-Chain</a></li>
<li><a href="#phan-3">Kỹ Thuật Chuẩn Hóa Double-CBOR &amp; Triệt Tiêu Lỗi Code 3116 (MalformedScripts)</a></li>
<li><a href="#phan-4">Chuẩn Hóa Plutus JSON (CIP-57) &amp; Giải Pháp Lỗi <code>BigInt(undefined)</code></a></li>
<li><a href="#phan-5">Quản Trị Execution Budget: Vô Hiệu Hóa Evaluator Tự Động &amp; Lỗi Code 3136</a></li>
<li><a href="#phan-6">Mổ Xẻ Từng Dòng Code 5 Hàm Giao Dịch Trong Lớp <code>AuctionContract</code></a></li>
<li><a href="#phan-7">Làm Chủ Thời Gian: POSIX Time, Slot Calibration &amp; Validity Range</a></li>
<li><a href="#phan-8">Phân Tích Chi Tiết Bộ 6 Kịch Bản Kiểm Thử Off-Chain (<code>lib/test_auction.ts</code>)</a></li>
<li><a href="#phan-9">Tích Hợp Giao Diện Web3 DApp Next.js 16 App Router (<code>app/page.tsx</code>)</a></li>
<li><a href="#phan-10">Bài tập thực hành</a></li>
<li><a href="#phan-11">Tổng Kết Toàn Bộ Module 11 &amp; Hướng Dẫn Vận Hành Preprod Testnet</a></li>
</ol>

<hr />

<h2 id="phan-1">1. Bức tranh Tầng Off-Chain trong Kiến trúc Web3 Cardano</h2>
<p>Trong kiến trúc Cardano EUTxO, Smart Contract on-chain không chủ động chạy như một tiến trình máy chủ. Nó chỉ đóng vai trò người thẩm định (Spending Validator) khi có một giao dịch gửi đến.</p>
<p>Nhiệm vụ của <strong>Tầng Off-Chain</strong> là cầu nối biến các thao tác của người dùng trên giao diện web thành các giao dịch Cardano EUTxO hợp lệ:</p>
<ol>
<li>Truy vấn đúng UTxO của sàn đấu giá trên mạng lưới thông qua Blockfrost Provider.</li>
<li>Đóng gói mã máy Plutus V3 theo chuẩn Double-CBOR để không bị Cardano Node từ chối.</li>
<li>Chuẩn hóa cấu trúc Datum và Redeemer theo đúng chuẩn CIP-57 Plutus JSON.</li>
<li>Quản trị ngân sách tính toán CPU/Memory tất định mà không bị sập vì lỗi Evaluator.</li>
<li>Cân bằng phí giao dịch, gắn chữ ký và submit lên blockchain an toàn.</li>
</ol>

<hr />

<h2 id="phan-2">2. Cấu trúc Thư mục &amp; Phân tích Chi tiết Các Tệp Mã Nguồn Off-Chain</h2>
<p>Toàn bộ mã nguồn off-chain và giao diện DApp nằm trong thư mục <code>frontend_app/</code>:</p>
<ul>
<li><code>lib/offchain.ts</code>: Lớp trung tâm <code>AuctionContract</code> kế thừa <code>TxInitiator</code>, điều phối <code>MeshTxBuilder</code> cho toàn bộ 5 nghiệp vụ giao dịch.</li>
<li><code>lib/common.ts</code>: Khởi tạo lớp cơ sở <code>TxInitiator</code>, cấu hình kết nối Blockfrost Provider và trích xuất thông tin ví kết nối chuẩn CIP-30.</li>
<li><code>lib/plutus.json</code>: Bản sao Plutus Blueprint được sinh ra từ lệnh <code>aiken build</code>.</li>
<li><code>lib/test_auction.ts</code>: Bộ 6 kịch bản kiểm thử độc lập mô phỏng lắp ráp giao dịch.</li>
<li><code>app/page.tsx</code>: Giao diện người dùng Web3 hiện đại xây dựng trên Next.js 16 và React 19.</li>
</ul>
<p><em>[📸 Chèn ảnh sơ đồ: Luồng kiến trúc Off-Chain — Người dùng (Browser) → Next.js 16 UI (app/page.tsx) → AuctionContract (lib/offchain.ts) đọc plutus.json &amp; truy vấn Blockfrost Provider → MeshTxBuilder trả TxHex chưa ký → Browser Wallet (Eternl/Lace) ký &amp; submit → Cardano Conway Ledger]</em></p>

<hr />

<h2 id="phan-3">3. Kỹ Thuật Chuẩn Hóa Double-CBOR &amp; Triệt Tiêu Lỗi Code 3116 (MalformedScripts)</h2>

<h4>Bản chất lỗi MalformedScripts 3116</h4>
<p>Khi biên dịch bằng <code>aiken build</code>, chuỗi <code>compiledCode</code> trong <code>plutus.json</code> được định dạng là <strong>Single-CBOR</strong> (1 lớp bọc CBOR bao quanh bytecode Flat). Khi đưa vào MeshJS thông qua các phương thức mặc định, SDK tự động giải mã và bóc mất lớp vỏ CBOR ngoài cùng này, làm lộ ra chuỗi Flat bytecode trần trụi (<code>01010032...</code>).</p>
<p>Khi gửi giao dịch lên mạng, Node Cardano Conway đọc Witness Set và thấy thiếu lớp bọc CBOR ByteString hợp lệ, lập tức trả về lỗi:</p>
<pre><code>{"code":3116,"message":"Some Plutus scripts in the witness set or in an output are invalid. Scripts must be well-formed flat-encoded Plutus scripts, CBOR-encoded. Yes, there's a double binary encoding..."}</code></pre>

<h4>Giải pháp kỹ thuật</h4>
<p>Áp dụng hàm <code>applyParamsToScript</code> từ <code>@meshsdk/core-cst</code> với mảng tham số rỗng <code>[]</code> để tự động đóng gói thêm một lớp vỏ CBOR thứ hai (Double-CBOR) trước khi tính Script Hash và địa chỉ:</p>
<pre><code>import { applyParamsToScript } from "@meshsdk/core-cst";
import blueprint from "./plutus.json";

export class AuctionContract extends TxInitiator {
  scriptCbor: string;
  scriptAddress: string;

  constructor(inputs: TxInitiatorInput) {
    super(inputs);

    // Chuẩn hóa Single-CBOR từ plutus.json sang Double-CBOR chuẩn Conway Ledger
    this.scriptCbor = applyParamsToScript(
      blueprint.validators[0].compiledCode,
      [],
      "JSON"
    );
    this.scriptAddress = this.getScriptAddress(this.scriptCbor);
  }
}</code></pre>
<p>Nhờ giải pháp này, chuỗi <code>this.scriptCbor</code> và địa chỉ <code>this.scriptAddress</code> khớp hoàn toàn với quy tắc thẩm định của Cardano Node (<code>addr_test1zzjluj...</code>). Lỗi 3116 được triệt tiêu hoàn toàn.</p>

<hr />

<h2 id="phan-4">4. Chuẩn Hóa Plutus JSON (CIP-57) &amp; Giải Pháp Lỗi <code>BigInt(undefined)</code></h2>

<h4>Bản chất lỗi</h4>
<p>Trong chuẩn CIP-57, đối tượng dữ liệu được biểu diễn dưới dạng: <code>{ "constructor": 0, "fields": [...] }</code>. Tuy nhiên, trong mã nguồn nội bộ của MeshJS, khi xây dựng các đối tượng Plutus Data dạng <code>"Mesh"</code>, thư viện tìm kiếm thuộc tính <code>data.alternative</code> để gọi <code>BigInt(data.alternative)</code>.</p>
<p>Khi sử dụng các helper tạo địa chỉ chuẩn như <code>pubKeyAddress()</code>, đối tượng trả về chỉ có trường <code>constructor</code> mà không có trường <code>alternative</code>. Giá trị <code>alternative</code> bị <code>undefined</code>, gây ra lỗi Runtime:</p>
<pre><code>TypeError: Cannot convert undefined to a BigInt</code></pre>

<h4>Hàm tiện ích <code>safePlutusJson</code></h4>
<p>Hàm duyệt đệ quy qua toàn bộ cây dữ liệu: bất cứ khi nào phát hiện một đối tượng có <code>fields</code> và có chỉ số constructor (hoặc alternative), nó đồng bộ đồng thời cả hai thuộc tính <code>constructor: tag</code> và <code>alternative: tag</code> bằng cùng một giá trị số nguyên, đồng thời chuyển đổi an toàn <code>bigint</code> thành kiểu số chuẩn:</p>
<pre><code>function safePlutusJson(obj: unknown): any {
  return JSON.parse(
    JSON.stringify(obj, (_, v) =&gt; {
      if (typeof v === "bigint") return Number(v);
      if (v &amp;&amp; typeof v === "object" &amp;&amp; !Array.isArray(v)) {
        const ctor = (v as any).constructor !== undefined ? Number((v as any).constructor) : undefined;
        const alt = (v as any).alternative !== undefined ? Number((v as any).alternative) : undefined;
        const tag = ctor !== undefined ? ctor : alt;
        if (tag !== undefined &amp;&amp; "fields" in (v as any)) {
          return {
            ...v,
            alternative: tag,
            constructor: tag,
          };
        }
      }
      return v;
    })
  );
}</code></pre>
<p>Khi kết hợp với cờ kiểu <code>"JSON"</code> khi gọi <code>.txInRedeemerValue()</code> và <code>.txOutInlineDatumValue()</code>, MeshJS tuần tự hóa dữ liệu hoàn hảo mà không bao giờ gặp lỗi BigInt.</p>

<hr />

<h2 id="phan-5">5. Quản Trị Execution Budget: Vô Hiệu Hóa Evaluator Tự Động &amp; Lỗi Code 3136</h2>
<p>Khi gọi <code>.complete()</code> trên <code>MeshTxBuilder</code>, thư viện thực hiện thuật toán <strong>Coin Selection</strong> để tự động chọn UTxO trả phí giao dịch. Quá trình này cần biết script tiêu tốn bao nhiêu CPU steps và Memory.</p>
<p>Nếu bật Evaluator tự động, Mesh gửi một bản nháp giao dịch tạm thời (chưa cân bằng phí) sang Ogmios hoặc Blockfrost để nhờ chạy thử. Tuy nhiên, Ogmios từ chối bản nháp này ngay ở Phase-1 Validation do số dư đầu vào chưa khớp với đầu ra. Nếu SDK bắt lỗi và điền một ngân sách giả định, giao dịch khi submit chính thức lên Cardano Node sẽ bị từ chối với lỗi <code>Code 3136: Unexpected Script Failure (Execution budget exceeded)</code>.</p>

<h4>Giải pháp kỹ thuật</h4>
<p>Chủ động vô hiệu hóa Evaluator tự động trong constructor của <code>AuctionContract</code>:</p>
<pre><code>if (this.mesh.evaluator) {
  console.log("[AuctionContract] Disabling evaluator — manual budgets will be used from txInRedeemerValue calls.");
  (this.mesh as any).evaluator = undefined;
}</code></pre>
<p>Thay vào đó, dựa trên số liệu benchmark on-chain ở Bài 11.2, chúng ta trực tiếp cung cấp Manual Budget an toàn cho từng lời gọi redeemer:</p>
<ul>
<li><code>MkBid</code>: <code>{ mem: 800_000, steps: 250_000_000 }</code></li>
<li><code>Update</code>: <code>{ mem: 350_000, steps: 100_000_000 }</code></li>
<li><code>Cancel</code>: <code>{ mem: 350_000, steps: 100_000_000 }</code></li>
<li><code>Close</code>: <code>{ mem: 700_000, steps: 200_000_000 }</code></li>
</ul>
<p>Giao dịch được xây dựng nhanh chóng, không phụ thuộc vào độ trễ của API đánh giá từ xa, và đảm bảo xác suất được mạng lưới chấp thuận cao.</p>

<hr />

<h2 id="phan-6">6. Mổ Xẻ Từng Dòng Code 5 Hàm Giao Dịch Trong Lớp <code>AuctionContract</code></h2>

<h4><code>startAuction</code>: Đưa NFT lên sàn &amp; Khóa cọc min-ADA</h4>
<p>Trước tiên, làm tròn <code>deadlineMs</code> về giây chẵn (khớp quy ước 1 slot = 1 giây của Cardano) và kiểm tra tính hợp lệ của các tham số đầu vào:</p>
<pre><code>startAuction = async (
  nftAssets: Asset[],
  minBidInLovelace: number,
  deadlineMs: number,
  minIncrementInLovelace: number = 1_000_000
) =&gt; {
  deadlineMs = Math.floor(deadlineMs / 1000) * 1000;
  ...
  if (!nftAssets || nftAssets.length === 0) {
    throw new Error("startAuction requires at least one NFT/Token asset.");
  }
  if (minBidInLovelace &lt;= 0) {
    throw new Error("minBidInLovelace must be greater than 0.");
  }
  if (minIncrementInLovelace &lt;= 0) {
    throw new Error("minIncrementInLovelace must be greater than 0.");
  }
  if (deadlineMs &lt;= Date.now()) {
    throw new Error("deadlineMs must be a future POSIX timestamp (ms).");
  }</code></pre>

<p>Tiếp theo, lọc sạch các đơn vị <code>lovelace</code> rác khỏi mảng <code>nftAssets</code> để khớp với kiểu <code>MValue</code> trên Aiken, tạo Inline Datum ban đầu (<code>highest_bid = None</code>) và dựng giao dịch gửi NFT vào Script Address (<code>MeshTxBuilder</code> sẽ tự động bổ sung lượng min-UTxO Lovelace):</p>
<pre><code>  this.mesh.reset();
  const { utxos, walletAddress } = await this.getWalletInfoForTx();

  const cleanNftAssets = nftAssets.filter((a) =&gt; a.unit !== "lovelace" &amp;&amp; a.unit !== "");
  if (cleanNftAssets.length === 0) {
    throw new Error("startAuction requires at least one NFT/Token asset (not ADA).");
  }

  const outputDatum = auctionDatum(
    walletAddress,
    deadlineMs,
    minBidInLovelace,
    minIncrementInLovelace,
    cleanNftAssets
  );

  await this.mesh
    .txOut(this.scriptAddress, cleanNftAssets)
    .txOutInlineDatumValue(outputDatum, "JSON")
    .changeAddress(walletAddress)
    .selectUtxosFrom(utxos)
    .complete();

  return this.mesh.txHex;
};</code></pre>

<h4><code>bid</code>: Đặt giá mới, Hoàn cọc Seller (First Bid) &amp; Atomic Refund (Outbid)</h4>
<p>Hàm làm mới UTxO từ Blockfrost để tránh lỗi Concurrency, giải mã Datum hiện tại và kiểm tra mức giá đặt mới (phải đạt ít nhất <code>min_bid</code> ở lượt đầu hoặc cao hơn giá cũ ít nhất <code>min_increment</code> ở lượt outbid):</p>
<pre><code>bid = async (auctionUtxo: UTxO, amountInLovelace: number) =&gt; {
  this.mesh.reset();
  const { utxos, walletAddress, collateral } = await this.getWalletInfoForTx();
  let targetUtxo = auctionUtxo;
  try {
    if (this.fetcher) {
      const fresh = await this._getUtxoByTxHash(auctionUtxo.input.txHash, this.scriptCbor);
      if (fresh) targetUtxo = fresh;
    }
  } catch (e) { ... }

  const decoded = decodeAuctionDatum(targetUtxo.output.plutusData!, this.networkId);
  const sellerAddress = decoded.sellerAddress;
  const deadlineMs = decoded.deadlineMs;
  const minBidInLovelace = decoded.minBidInLovelace;
  const minIncrementInLovelace = decoded.minIncrementInLovelace || 1_000_000;
  const previousHighestBidder = decoded.highestBidderAddress;
  const previousHighestBidAmount = decoded.highestBidAmount || 0;

  if (amountInLovelace &lt; minBidInLovelace) {
    throw new Error(`Bid amount (${amountInLovelace / 1e6} ADA) must be at least min bid (${minBidInLovelace / 1e6} ADA).`);
  }
  if (previousHighestBidAmount &amp;&amp; amountInLovelace &lt; previousHighestBidAmount + minIncrementInLovelace) {
    throw new Error(`Giá đặt mới (${amountInLovelace / 1e6} ADA) phải cao hơn giá cao nhất hiện tại ít nhất ${minIncrementInLovelace / 1e6} ADA (tối thiểu ${(previousHighestBidAmount + minIncrementInLovelace) / 1e6} ADA).`);
  }</code></pre>

<p>Sau đó, tạo Datum mới, chuẩn bị mảng tài sản <code>scriptAmount</code> gồm NFT và số tiền bid mới, tính cận trên <code>invalidHereafterSlot</code> (trước deadline ít nhất 2 slot) và khởi tạo transaction builder chi tiêu Script UTxO với manual budget <code>{ mem: 800000, steps: 250000000 }</code>:</p>
<pre><code>  const nftAssets = targetUtxo.output.amount.filter((a) =&gt; a.unit !== "lovelace");
  const outputDatum = auctionDatum(
    sellerAddress,
    deadlineMs,
    minBidInLovelace,
    minIncrementInLovelace,
    nftAssets,
    walletAddress,
    amountInLovelace
  );

  const scriptAmount: Asset[] = [
    { unit: "lovelace", quantity: amountInLovelace.toString() },
    ...nftAssets,
  ];

  const currentSlot = posixToSlot(Date.now(), this.networkId);
  const deadlineSlot = posixToSlot(deadlineMs, this.networkId);
  const invalidHereafterSlot = Math.min(deadlineSlot - 2, currentSlot + 600);

  const builder = this.mesh
    .spendingPlutusScript(this.languageVersion)
    .txIn(
      targetUtxo.input.txHash,
      targetUtxo.input.outputIndex,
      targetUtxo.output.amount,
      targetUtxo.output.address
    )
    .txInScript(this.scriptCbor)
    .txInInlineDatumPresent()
    .txInRedeemerValue(mkBidRedeemer(walletAddress, amountInLovelace), "JSON", { mem: 800000, steps: 250000000 })
    .txOut(this.scriptAddress, scriptAmount)
    .txOutInlineDatumValue(outputDatum, "JSON");</code></pre>

<p>Xử lý phân nhánh hoàn tiền cốt lõi: nếu là <strong>Outbid</strong> thì tạo output Atomic Push Refund hoàn 100% tiền cho <code>previousHighestBidder</code>; nếu là <strong>Lượt Bid Đầu Tiên</strong> thì trích xuất khoản tiền cọc min-ADA ban đầu (kiểm tra cả <code>unit === "lovelace"</code> và <code>unit === ""</code>) trả thẳng về ví <code>sellerAddress</code>, rồi gắn <code>invalidHereafter</code> và <code>collateral</code> để hoàn tất:</p>
<pre><code>  if (previousHighestBidder &amp;&amp; previousHighestBidAmount &gt; 0) {
    builder.txOut(previousHighestBidder, [
      { unit: "lovelace", quantity: previousHighestBidAmount.toString() },
    ]);
  } else {
    const lovelaceEntry = targetUtxo.output.amount.find((a) =&gt; a.unit === "lovelace" || a.unit === "");
    const initialLovelace = lovelaceEntry ? lovelaceEntry.quantity.toString() : "2000000";
    builder.txOut(sellerAddress, [
      { unit: "lovelace", quantity: initialLovelace },
    ]);
  }

  await builder
    .invalidHereafter(invalidHereafterSlot)
    .changeAddress(walletAddress)
    .txInCollateral(
      collateral.input.txHash,
      collateral.input.outputIndex,
      collateral.output.amount,
      collateral.output.address
    )
    .selectUtxosFrom(utxos)
    .complete();

  return this.mesh.txHex;
};</code></pre>

<h4><code>update</code>: Cập nhật giá sàn khởi điểm &amp; Bảo toàn NFT</h4>
<p>Hàm kiểm tra <code>newMinBidInLovelace &gt; 0</code>, làm mới UTxO, giải mã Datum bằng <code>safePlutusJson(parseAuctionDatum(...))</code> và kiểm tra quyền chính chủ (<code>userPkh === sellerPkh</code>), trạng thái chưa có bid (<code>tag === 1</code>) và còn trước deadline:</p>
<pre><code>update = async (auctionUtxo: UTxO, newMinBidInLovelace: number) =&gt; {
  if (newMinBidInLovelace &lt;= 0) {
    throw new Error("newMinBidInLovelace must be greater than 0.");
  }

  this.mesh.reset();
  const { utxos, walletAddress, collateral } = await this.getWalletInfoForTx();

  let targetUtxo = auctionUtxo;
  try {
    if (this.fetcher) {
      const fresh = await this._getUtxoByTxHash(auctionUtxo.input.txHash, this.scriptCbor);
      if (fresh) targetUtxo = fresh;
    }
  } catch (e) { ... }

  if (!targetUtxo.output.plutusData) {
    throw new Error("Target auction UTxO missing Plutus inline datum.");
  }

  const inlineDatum = safePlutusJson(parseAuctionDatum(targetUtxo.output.plutusData)) as any;
  const sellerAddress = serializeAddressObj(inlineDatum.fields[0], this.networkId);
  ...
  const { pubKeyHash: userPkh } = deserializeAddress(walletAddress);
  const { pubKeyHash: sellerPkh } = deserializeAddress(sellerAddress);

  if (userPkh !== sellerPkh) {
    throw new Error("Only the auction seller can update the minimum bid.");
  }
  const isNoBidsYet = tag === 1;
  if (!isNoBidsYet) {
    throw new Error("Cannot update price after bids have been placed.");
  }
  if (deadlineMs &lt;= Date.now()) {
    throw new Error("Cannot update price after auction deadline has passed.");
  }</code></pre>

<p>Tạo <code>outputDatum</code> mới giữ nguyên mọi trường cấu hình (chỉ cập nhật <code>min_bid</code>), chuyển nguyên vẹn <code>targetUtxo.output.amount</code> (gồm cả NFT lẫn min-ADA cọc) vào lại Script Output mới để thỏa mãn <code>is_asset_preserved</code> trên on-chain và gắn chữ ký <code>sellerPkh</code>:</p>
<pre><code>  const nftAssets = targetUtxo.output.amount.filter((a) =&gt; a.unit !== "lovelace");
  const outputDatum = auctionDatum(
    sellerAddress,
    deadlineMs,
    newMinBidInLovelace,
    minIncrementInLovelace,
    nftAssets
  );

  const currentSlot = posixToSlot(Date.now(), this.networkId);
  const deadlineSlot = posixToSlot(deadlineMs, this.networkId);
  const invalidHereafterSlot = Math.min(deadlineSlot - 2, currentSlot + 600);

  await this.mesh
    .spendingPlutusScript(this.languageVersion)
    .txIn(
      targetUtxo.input.txHash,
      targetUtxo.input.outputIndex,
      targetUtxo.output.amount,
      targetUtxo.output.address
    )
    .txInScript(this.scriptCbor)
    .txInInlineDatumPresent()
    .txInRedeemerValue(updateRedeemer(newMinBidInLovelace), "JSON", { mem: 350000, steps: 100000000 })
    .txOut(this.scriptAddress, targetUtxo.output.amount)
    .txOutInlineDatumValue(outputDatum, "JSON")
    .requiredSignerHash(sellerPkh)
    .invalidHereafter(invalidHereafterSlot)
    .changeAddress(walletAddress)
    .txInCollateral(
      collateral.input.txHash,
      collateral.input.outputIndex,
      collateral.output.amount,
      collateral.output.address
    )
    .selectUtxosFrom(utxos)
    .complete();

  return this.mesh.txHex;
};</code></pre>

<h4><code>cancel</code>: Hủy đấu giá thu hồi toàn bộ tài sản (Unconstrained Deadline)</h4>
<p>Hàm kiểm tra phiên đấu giá chưa có ai đặt giá và ví hiện tại là chính chủ Seller:</p>
<pre><code>cancel = async (auctionUtxo: UTxO) =&gt; {
  this.mesh.reset();
  const { utxos, walletAddress, collateral } = await this.getWalletInfoForTx();
  let targetUtxo = auctionUtxo;
  try {
    if (this.fetcher) {
      const fresh = await this._getUtxoByTxHash(auctionUtxo.input.txHash, this.scriptCbor);
      if (fresh) targetUtxo = fresh;
    }
  } catch (e) { ... }

  if (!targetUtxo.output.plutusData) {
    throw new Error("Target auction UTxO missing Plutus inline datum.");
  }

  const decoded = decodeAuctionDatum(targetUtxo.output.plutusData, this.networkId);
  const deadlineMs = decoded.deadlineMs;

  if (decoded.highestBidderAddress) {
    throw new Error("Không thể hủy phiên đấu giá khi đã có người đặt giá!");
  }

  const { pubKeyHash: userPkh } = deserializeAddress(walletAddress);
  const sellerPkh =
    decoded.sellerPkh ||
    (decoded.sellerAddress
      ? deserializeAddress(decoded.sellerAddress).pubKeyHash
      : "");

  if (sellerPkh &amp;&amp; userPkh !== sellerPkh) {
    throw new Error("Only the auction seller can cancel this auction.");
  }</code></pre>

<p>Dựng giao dịch hoàn trả trọn vẹn <code>targetUtxo.output.amount</code> (NFT + tiền cọc min-ADA) về ví Seller và thiết lập <code>invalidHereafter</code> linh hoạt cho cả trước lẫn sau deadline:</p>
<pre><code>  const currentSlot = posixToSlot(Date.now(), this.networkId);
  const deadlineSlot = posixToSlot(deadlineMs, this.networkId);

  const builder = this.mesh
    .spendingPlutusScript(this.languageVersion)
    .txIn(
      targetUtxo.input.txHash,
      targetUtxo.input.outputIndex,
      targetUtxo.output.amount,
      targetUtxo.output.address
    )
    .txInInlineDatumPresent()
    .txInRedeemerValue(cancelRedeemer(), "JSON", { mem: 350000, steps: 100000000 })
    .txInScript(this.scriptCbor)
    .txOut(walletAddress, targetUtxo.output.amount)
    .requiredSignerHash(sellerPkh || userPkh);

  if (Date.now() &lt; deadlineMs) {
    const invalidHereafterSlot = Math.min(deadlineSlot - 2, currentSlot + 600);
    builder.invalidHereafter(invalidHereafterSlot);
  } else {
    builder.invalidHereafter(currentSlot + 600);
  }

  await builder
    .changeAddress(walletAddress)
    .txInCollateral(
      collateral.input.txHash,
      collateral.input.outputIndex,
      collateral.output.amount,
      collateral.output.address
    )
    .selectUtxosFrom(utxos)
    .complete();

  return this.mesh.txHex;
};</code></pre>

<h4><code>close</code>: Chốt phiên sau Deadline &amp; Kết toán cho Winner / Seller</h4>
<p>Kiểm tra phiên đấu giá bắt buộc phải có người thắng cuộc (nếu không có bid, người bán phải dùng <code>cancel</code> để thu hồi tài sản):</p>
<pre><code>close = async (auctionUtxo: UTxO) =&gt; {
  this.mesh.reset();
  const { utxos, walletAddress, collateral } = await this.getWalletInfoForTx();
  let targetUtxo = auctionUtxo;
  try {
    if (this.fetcher) {
      const fresh = await this._getUtxoByTxHash(auctionUtxo.input.txHash, this.scriptCbor);
      if (fresh) targetUtxo = fresh;
    }
  } catch (e) { ... }

  if (!targetUtxo.output.plutusData) {
    throw new Error("Target auction UTxO missing Plutus inline datum.");
  }

  const decoded = decodeAuctionDatum(targetUtxo.output.plutusData!, this.networkId);
  const sellerAddress = decoded.sellerAddress;
  const deadlineMs = decoded.deadlineMs;
  const highestBidderAddress = decoded.highestBidderAddress;
  const highestBidAmount = decoded.highestBidAmount || 0;

  if (!highestBidderAddress || highestBidAmount &lt;= 0) {
    throw new Error("Không thể Close phiên đấu giá khi không có người đặt giá. Người bán vui lòng sử dụng chức năng Hủy (Cancel) để thu hồi tài sản an toàn.");
  }</code></pre>

<p>Tạo 2 outputs phân phối (NFT + 2 ADA min-UTxO cho <code>highestBidderAddress</code>, tiền thắng cuộc cho <code>sellerAddress</code>), sau đó ép cận dưới <code>lowerBoundSlot = deadlineSlot + 1</code> và gắn <code>.invalidBefore(lowerBoundSlot)</code> để thỏa mãn <code>interval.is_entirely_after</code> trên on-chain:</p>
<pre><code>  const nftAssets = targetUtxo.output.amount.filter((a) =&gt; a.unit !== "lovelace");

  const builder = this.mesh
    .spendingPlutusScript(this.languageVersion)
    .txIn(
      targetUtxo.input.txHash,
      targetUtxo.input.outputIndex,
      targetUtxo.output.amount,
      targetUtxo.output.address
    )
    .txInScript(this.scriptCbor)
    .txInInlineDatumPresent()
    .txInRedeemerValue(closeRedeemer(), "JSON", { mem: 700000, steps: 200000000 });

  const MIN_UTXO_LOVELACE = 2_000_000;
  const sellerLovelace = Math.max(highestBidAmount, MIN_UTXO_LOVELACE);
  const nftOutputAssets = [
    ...nftAssets,
    { unit: "lovelace", quantity: "2000000" },
  ];
  builder
    .txOut(highestBidderAddress, nftOutputAssets)
    .txOut(sellerAddress, [{ unit: "lovelace", quantity: sellerLovelace.toString() }]);

  const deadlineSlot = posixToSlot(deadlineMs, this.networkId);
  const currentSlot = posixToSlot(Date.now(), this.networkId);

  if (currentSlot &lt;= deadlineSlot) {
    throw new Error("Phiên đấu giá chưa kết thúc (chưa quá hạn chót).");
  }

  const lowerBoundSlot = deadlineSlot + 1;
  const upperBoundSlot = currentSlot + 600;

  await builder
    .invalidBefore(lowerBoundSlot)
    .invalidHereafter(upperBoundSlot)
    .changeAddress(walletAddress)
    .txInCollateral(
      collateral.input.txHash,
      collateral.input.outputIndex,
      collateral.output.amount,
      collateral.output.address
    )
    .selectUtxosFrom(utxos)
    .complete();

  return this.mesh.txHex;
};</code></pre>

<hr />

<h2 id="phan-7">7. Làm Chủ Thời Gian: POSIX Time, Slot Calibration &amp; Validity Range</h2>
<p>Bảng tra cứu thiết lập thời gian cho toàn bộ 5 hành động:</p>

<table style="border-collapse: collapse; width: 100%; margin: 16px 0 24px 0;" border="1" cellspacing="0" cellpadding="8">
<thead>
<tr style="background-color: #f2f2f2;">
<th>Hành động</th>
<th>Điều kiện On-chain trong Validator</th>
<th>Thiết lập <code>invalidBefore</code></th>
<th>Thiết lập <code>invalidHereafter</code></th>
</tr>
</thead>
<tbody>
<tr>
<td><code>startAuction</code></td>
<td>Không kiểm tra thời gian</td>
<td>Không cần đặt</td>
<td>Không cần đặt</td>
</tr>
<tr>
<td><code>bid</code></td>
<td><code>interval.is_entirely_before(range, deadline)</code></td>
<td>Không cần đặt</td>
<td><code>Math.min(deadlineSlot - 2, currentSlot + 600)</code></td>
</tr>
<tr>
<td><code>update</code></td>
<td><code>interval.is_entirely_before(range, deadline)</code></td>
<td>Không cần đặt</td>
<td><code>Math.min(deadlineSlot - 2, currentSlot + 600)</code></td>
</tr>
<tr>
<td><code>cancel</code></td>
<td>Không ràng buộc deadline</td>
<td>Không cần đặt</td>
<td><code>Math.min(deadlineSlot - 2, currentSlot + 600)</code> (trước deadline) hoặc <code>currentSlot + 600</code> (sau deadline)</td>
</tr>
<tr>
<td><code>close</code></td>
<td><code>interval.is_entirely_after(range, deadline)</code></td>
<td><code>deadlineSlot + 1</code> (<strong>Bắt buộc</strong>)</td>
<td><code>currentSlot + 600</code> (Buffer 10 phút)</td>
</tr>
</tbody>
</table>

<p>Hàm <code>posixToSlot()</code> sử dụng thông số chính thức của mạng Cardano (trên Preprod: <code>zeroTime = 1654041600000</code>, <code>slotLength = 1000</code>). Buffer 600 slots (10 phút) ở cận trên là khoảng thời gian lý tưởng để giao dịch được các Staking Pools đóng vào block trước khi giao dịch hết hạn.</p>

<hr />

<h2 id="phan-8">8. Phân Tích Chi Tiết Bộ 6 Kịch Bản Kiểm Thử Off-Chain (<code>lib/test_auction.ts</code>)</h2>
<p>File <code>frontend_app/lib/test_auction.ts</code> cung cấp bộ kiểm thử độc lập mô phỏng dựng toàn bộ các loại giao dịch mà không cần kết nối ví thật:</p>
<pre><code>cd frontend_app
npx tsx lib/test_auction.ts</code></pre>

<h4>Danh sách 6 kịch bản kiểm thử thực tế</h4>
<ul>
<li><strong>SCENARIO 1</strong> (<code>testStartAuctionScenario</code>): Tạo và kiểm tra cấu trúc Plutus Inline Datum 6 trường (với <code>highest_bid</code> khởi tạo ở constructor <code>1</code> — <code>None</code>).</li>
<li><strong>SCENARIO 2</strong> (<code>testStartAuctionTxBuilding</code>): Dựng hoàn chỉnh mã hex giao dịch mở sàn (<code>startAuction</code>).</li>
<li><strong>SCENARIO 3</strong> (<code>testUpdateTxBuilding</code>): Dựng mã hex sửa giá sàn (<code>update</code>), kiểm tra bảo toàn NFT trong Continuing Output.</li>
<li><strong>SCENARIO 4</strong> (<code>testCancelTxBuilding</code>): Dựng mã hex hủy phiên (<code>cancel</code>), hoàn trả 100% tài sản về ví Seller.</li>
<li><strong>SCENARIO 5</strong> (<code>testBidTxBuilding</code>): Dựng mã hex đặt giá mới (<code>bid</code>), kiểm tra output hoàn cọc min-ADA cho Seller / Atomic Refund cho bidder cũ.</li>
<li><strong>SCENARIO 6</strong> (<code>testCloseTxBuilding</code>): Dựng mã hex chốt phiên (<code>close</code>) sau deadline, phân phối NFT cho Winner và ADA cho Seller.</li>
</ul>

<hr />

<h2 id="phan-9">9. Tích Hợp Giao Diện Web3 DApp Next.js 16 App Router (<code>app/page.tsx</code>)</h2>
<p>File <code>frontend_app/app/page.tsx</code> là điểm tiếp xúc trực tiếp giữa người dùng và blockchain. Giao diện sử dụng hook <code>useWallet()</code> từ <code>@meshsdk/react</code>, tải danh sách phiên đấu giá khi mở trang qua <code>fetchAuctionItems()</code> và khởi tạo <code>AuctionContract</code> qua hàm <code>buildAuctionContract()</code>:</p>
<pre><code>const { wallet, connected, connect } = useWallet();

useEffect(() =&gt; {
  fetchAuctionItems();
}, []);

function buildAuctionContract() {
  const provider = new BlockfrostProvider(BLOCKFROST_KEY);
  return new AuctionContract({
    mesh: new MeshTxBuilder({ fetcher: provider, submitter: provider, evaluator: provider }),
    wallet,
    fetcher: provider,
    networkId: 0,
  });
}</code></pre>

<h4>Tính năng giao diện</h4>
<ul>
<li>Sử dụng component <code>&lt;CardanoWallet /&gt;</code> từ <code>@meshsdk/react</code> (kèm hỗ trợ kết nối nhanh ví Eternl) giúp kết nối mọi loại ví CIP-30 phổ biến trên Cardano.</li>
<li>Tải danh sách UTxO đang khóa tại Script Address qua <code>fetchAuctionItems()</code> khi mở trang, cung cấp nút <strong>Refresh</strong> thủ công và tự động gọi lại <code>setTimeout(fetchAuctionItems, 4000)</code> sau mỗi giao dịch submit thành công.</li>
<li>Tự động phân quyền tương tác: Seller có nút sửa/hủy khi chưa có ai bid; Bidder có ô nhập giá hiển thị mức hợp lệ tối thiểu tiếp theo; nút Chốt Phiên (Close) chỉ hiển thị khi đã qua deadline và có người thắng cuộc.</li>
</ul>

<hr />

<h2 id="phan-10">10. Bài tập thực hành</h2>
<p>Trong phần bài tập của bài 2, chúng ta đã bổ sung một số tính năng mới cho hợp đồng. Nhiệm vụ của các bạn trong bài học này là cập nhật off-chain và frontend code để hỗ trợ các tính năng đó:</p>
<ol>
<li>Nhận diện phiên đấu giá hợp lệ trong địa chỉ hợp đồng bằng Token định danh.</li>
<li>Tích hợp cơ chế Phí Sàn khi <code>Cancel</code>/<code>Close</code>: khi <code>Cancel</code>, bắt buộc chuyển phí cố định 1 ADA về địa chỉ nhà phát triển; khi <code>Close</code>, phí được tính bằng 1% giá trúng đấu giá (khấu trừ vào khoản trả cho seller), nhưng không nhỏ hơn 1 ADA để đảm bảo không gặp lỗi min-ADA.</li>
</ol>

<hr />

<h2 id="phan-11">11. Tổng Kết Toàn Bộ Module 11 &amp; Hướng Dẫn Vận Hành Preprod Testnet</h2>
<p>Các bước chạy thử nghiệm thực tế trên mạng Cardano Preprod Testnet:</p>
<ol>
<li>Đăng ký tài khoản tại <code>blockfrost.io</code>, tạo project trên mạng Cardano Preprod và lấy API Key.</li>
<li>Tạo file <code>.env.local</code> trong thư mục <code>frontend_app/</code> với nội dung: <code>NEXT_PUBLIC_BLOCKFROST_KEY=preprodYourApiKeyHere</code>.</li>
<li>Cài đặt tiện ích ví Eternl hoặc Lace trên trình duyệt Chrome, chuyển sang mạng Preprod và nhận tADA miễn phí từ faucet chính thức.</li>
<li>Trong thư mục <code>frontend_app/</code>, chạy lệnh <code>npm run dev</code>, truy cập <code>http://localhost:3000</code>, kết nối ví và tiến hành phiên đấu giá NFT phi tập trung đầu tiên.</li>
</ol>

<hr />

<p><strong>Chúc mừng bạn đã hoàn thành trọn vẹn Module 11 — English Auction dApp trên Cardano!</strong> Hẹn gặp lại các bạn ở các module tiếp theo của khóa học.</p>
