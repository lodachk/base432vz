# base432vzimport time
from collections import defaultdict, deque
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

TRANSFER_TOPIC = Web3.keccak(
    text="Transfer(address,address,uint256)"
).hex()

WINDOW_BLOCKS = 10
HISTORY_WINDOWS = 6

DROP_THRESHOLD = 0.80  # 80% collapse


def main():
    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect to Base RPC")

    print("Connected to Base")
    print("Detecting token activity collapse...\n")

    last_block = w3.eth.block_number

    token_history = defaultdict(
        lambda: deque(maxlen=HISTORY_WINDOWS)
    )

    while True:
        try:
            current_block = w3.eth.block_number

            if current_block >= last_block + WINDOW_BLOCKS:

                from_block = current_block - WINDOW_BLOCKS
                to_block = current_block

                logs = w3.eth.get_logs({
                    "fromBlock": from_block,
                    "toBlock": to_block,
                    "topics": [TRANSFER_TOPIC]
                })

                current_activity = defaultdict(int)

                for log in logs:
                    token = log["address"]
                    current_activity[token] += 1

                print(f"\nBlocks {from_block} → {to_block}")

                for token, activity in current_activity.items():

                    history = token_history[token]

                    if len(history) >= 3:

                        avg_previous = sum(history) / len(history)

                        if avg_previous > 0:

                            drop = 1 - (activity / avg_previous)

                            if drop >= DROP_THRESHOLD:

                                print("📉 Token Activity Collapse")
                                print("Token:", token)
                                print("Current activity:", activity)
                                print("Previous avg:", round(avg_previous, 2))
                                print("Drop:", round(drop * 100, 2), "%")
                                print()

                    history.append(activity)

                last_block = current_block

            time.sleep(3)

        except Exception as e:
            print("Error:", e)
            time.sleep(5)


if __name__ == "__main__":
    main()
