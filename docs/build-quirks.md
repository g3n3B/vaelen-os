# Vaelen OS Build Quirks

## gcc 15 PIE default
gcc 15 builds PIE by default. Add to configure:
  CFLAGS="-fPIE -fPIC" --host=x86_64-pc-linux-gnu

## Kernel build
Use HOSTCFLAGS not CFLAGS:
  make defconfig HOSTCFLAGS="-fno-PIE" HOSTLDFLAGS="-no-pie"
  make -j6 HOSTCFLAGS="-fno-PIE" HOSTLDFLAGS="-no-pie"

## GRUB extra_deps.lst missing
  touch /sources/grub-2.12/grub-core/extra_deps.lst

## GRUB gcc cannot link at address 0x2000
Create a no-PIE gcc wrapper at /usr/local/bin/gcc-nopie
Then configure with CC=/usr/local/bin/gcc-nopie

## systemd config.h fixes
  sed -i 's/#define HAVE_REALLOCARRAY 0/#define HAVE_REALLOCARRAY 1/' config.h
  sed -i 's/#define HAVE_FSCONFIG 0/#define HAVE_FSCONFIG 1/' config.h

## systemd meson PIE flags
Add to meson-cross.ini under [built-in options]:
  c_args = ['-fPIE', '-fPIC']
  cpp_args = ['-fPIE', '-fPIC']
  c_link_args = ['-pie']
  cpp_link_args = ['-pie']

## QEMU root partition
grub.cfg must use root=/dev/sda2 not root=/dev/loop0p2

## modprobe path
ln -s /usr/sbin/modprobe /sbin/modprobe
