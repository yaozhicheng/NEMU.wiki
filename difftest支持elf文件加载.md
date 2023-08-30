
### 1. 通过xs-env搭建环境。

参考 https://github.com/OpenXiangShan/xs-env/tree/master

用NanhuV3替换Xiangshan
```
cd xs-env
rm -rf XiangShan
git clone https://github.com/Siudya/Nanhu-V3.git
mv Nanhu-V3 XiangShan
```

### 2. 替换并编译NEMU（elf）
```
cd xs-env
. env.sh
rm -rf NEMU
git clone https://github.com/yaozhicheng/NEMU.git
cd NEMU
make riscv64-xs-ref_defconfig  # 目前只有这个配置能用
make menuconfig                # 进入 Memory Configuration  ---> 开启 Use sparse memory model
make                           # 编译生成 build/riscv64-nemu-interpreter-so
```

如果出现 softfloat.a 连接错误，进入 resource/softfloat/repo/build/Linux-x86_64-GCC/
编辑 Makefile，在COMPILE_C中添加 -fPIC：
```
cd resource/softfloat/repo/build/Linux-x86_64-GCC/
vim Makefile

...
COMPILE_C = \
  gcc -c -Werror-implicit-function-declaration -fPIC -DSOFTFLOAT_FAST_INT64 \
    $(SOFTFLOAT_OPTS) $(C_INCLUDES) -O2 -o $@
MAKELIB = ar crs $@
...
```
然后make clean && make重新编译 softfloat.a

### 3. 替换difftest并编译
```
cd xs-env
cd XiangShan
rm -rf difftest
git clone -b SpMem https://github.com/yaozhicheng/difftest.git # 采用 SpMem分支
make emu EMU_THREADS=8 CONFIG_USE_SPARSEMM=1 -j20              # CONFIG_USE_SPARSEMM=1 开启 elf支持
```

### 4. 运行elf文件
```
./build/emu -b 0 -e 0 -i ./ready-to-run/amtest-riscv64-xs.elf --diff ../NEMU/build/riscv64-nemu-interpreter-so
```