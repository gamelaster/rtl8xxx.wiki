```c
typedef struct sdio_data
{
	u8  func_number;

	u8  tx_block_mode;
	u8  rx_block_mode;
	u32 block_transfer_len; // SDIO block transfer length

	struct sdio_func	 *func; // SDIO func
	void *sys_sdio_irq_thd;
} SDIO_DATA, *PSDIO_DATA;
```