This is the mainline kernel

git clone git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
cd linux

This is the linux-next kernel, To upstream your changes use this kernel
#git clone https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git
cd linux-next

Create/Modify any of the sources file in linux-next tree and check by checkpatch.pl

linux-next/scripts/checkpatch.pl -f <filename> 
syntax/kernel coding standards checking of the file

linux-next/scripts/checkpatch.pl -f --strict <filename> 
This will have detailed checking

Sometimes minor warning can be ignored. Fixing all the errors and warning is the best to send the patch for review.

Compile the src
linux-next/make -j<jobs>

To do cross compile
TC64=<path>/linux/gcc-linaro-6.3.1-2017.02-x86_64_aarch64-linux-gnu/bin/aarch64-linux-gnu-
linux-next/make CROSS_COMPILE=$TC64 ARCH=arm64 -j<jobs>

git commit your changes
subject, description, author, Signed-off-by:
mention the revision changes

example: committing format of a patch, v1-vn is the tracker for the patch

----------------------------------------------
 <_subject> : min description

......

......

Detailed description 

......

- vn minimum description
.
.
- v1 minimum description
.......

Signed-off-by: Vinay Simha BN <simhavcs@gmail.com>

Reviewed-by: 

Reviewed-by: 

..
---
v1:
 Initial Version

v2:
 * changes done 

..

vn: 
 *
----------------------------------------------

--- : used to track the version of the patch , after it applied to mainline below the contents of --- will not be reflected.
Reviewed-by: - will be updated after patch is reviewed-by the maintainers.

To send the patch to mainline for review
git send-email --cc-cmd=scripts/get_maintainer.pl -1

If there is only single patch, if multiple(n) patches are created use -n

We need to resend patches after each review, add the preferred version(v) number and annotate if
any subject modification required
git send-email --cc-cmd=scripts/get_maintainer.pl -2 --subject-prefix="PATCH v4" --annotate

If writing a new driver, we need to add the device-tree yaml(earlier it was a text file) for supporting the 
documentation of the driver file. Before submitting the yaml file we can verify the syntax/kernel standards
by compiling the yaml file.

example:
make CROSS_COMPILE=$TC64 ARCH=arm64
DT_SCHEMA_FILES=Documentation/devicetree/bindings/display/bridge/toshiba,tc358775.yaml
dt_binding_check

Once all the criteria/features of the patch reviewed-verified and acknowledge by all the maintainers/kernel test robot, it will be applied to linux.git stable kernel.
Review process timeline cannot be predicted, since maintainers will be in different timezone and availability of there time. 