# Lord of Chess

A single-file, browser-based 3D chess game with a walnut-framed board, algebraic coordinates, wood-grain finishes, and all six piece types built from open-source Staunton STL meshes. The board camera automatically fits the complete frame on portrait screens.

**Play it:** https://madec2017.github.io/lord-of-chess/

## Play locally or invite a friend

Select a piece and a highlighted destination to move. `chess.js` handles legal movement, castling, en passant, promotion, check, and checkmate. **New game** resets the board; **Undo** is available for local play.

Choose **Friend room** to create an invitation. Share its 8-digit PIN, QR code, or invite link. The invited player joins by opening the link or entering the PIN. The game assigns opposite colors at random and rotates each board to match its player's side. A room accepts one opponent; extra connections are refused. The host can end the room, and the guest can leave.

## Piece sources and license

The Pawn, Rook, Knight, Bishop, Queen, and King meshes are from [clarkerubber/Staunton-Pieces](https://github.com/clarkerubber/Staunton-Pieces) and are distributed under its MIT license. The original STL files, full license, and per-piece source URLs are in [`assets/staunton-source/`](assets/staunton-source/). Normalized, compressed mesh data is embedded in `index.html`; the existing wood-grain finishes remain applied in the game.

## Current scope and limitations

Friend rooms use PeerJS for peer-to-peer data connections and PeerJS Cloud for signaling. The room PIN is an invitation code, not an account identity or a ranked-security credential. The host's browser validates incoming moves and relays board state, so the host must keep the page open. There is not yet a trusted game server, account system, saved profile, persistent stats, or match history. Do not treat rooms as cheat-proof competitive or ranked games.

The single-file `index.html` loads Three.js, `chess.js`, PeerJS, and QR generation from public CDNs, so an internet connection is required.
