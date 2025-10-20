from web3 import Web3
from eth_account import Account
import json
import time

ARBITRUM_RPC = "https://arb1.arbitrum.io/rpc"
UNISWAP_V3_ROUTER = "0xE592427A0AEce92De3Edee1F18E0157C05861564"

# ABI для свапа (упрощенная)
SWAP_ABI = [
    {
        "inputs": [
            {"name": "params", "type": "tuple", 
             "components": [
                 {"name": "tokenIn", "type": "address"},
                 {"name": "tokenOut", "type": "address"},
                 {"name": "fee", "type": "uint24"},
                 {"name": "recipient", "type": "address"},
                 {"name": "deadline", "type": "uint256"},
                 {"name": "amountIn", "type": "uint256"},
                 {"name": "amountOutMinimum", "type": "uint256"},
                 {"name": "sqrtPriceLimitX96", "type": "uint160"}
             ]}
        ],
        "name": "exactInputSingle",
        "outputs": [{"name": "amountOut", "type": "uint256"}],
        "stateMutability": "payable",
        "type": "function"
    }
]

def swap_usdc_to_eth(amount_usdc, slippage=5):
    web3 = Web3(Web3.HTTPProvider(ARBITRUM_RPC))
    account = Account.from_key(PRIVATE_KEY)
    
    # Параметры свапа
    params = (
        "0xaf88d065e77c8cC2239327C5EDb3A432268e5831",  # USDC
        "0x0000000000000000000000000000000000000000",  # ETH
        500,  # 0.05% fee
        account.address,
        int(time.time()) + 300,  # 5 минут
        int(amount_usdc * 10**6),  # USDC 6 decimals
        0,  # minimum out
        0
    )
    
    contract = web3.eth.contract(address=UNISWAP_V3_ROUTER, abi=SWAP_ABI)
    
    # Approve USDC (если нужно)
    # ...
    
    # Выполнить свап
    tx = contract.functions.exactInputSingle(params).build_transaction({
        'from': account.address,
        'gas': 300000,
        'gasPrice': web3.to_wei('0.1', 'gwei'),
        'nonce': web3.eth.get_transaction_count(account.address),
    })
    
    signed_tx = web3.eth.account.sign_transaction(tx, PRIVATE_KEY)
    tx_hash = web3.eth.send_raw_transaction(signed_tx.rawTransaction)
    
    print(f"✅ Свап выполнен! Hash: {tx_hash.hex()}")

# Использование
swap_usdc_to_eth(100)  # Свапать 100 USDC
