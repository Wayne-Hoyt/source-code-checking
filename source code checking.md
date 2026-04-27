<br />

## <font color=SkyBlue>[How to check a package's source code on the local server?]</font>
< After RHEL 7 >
~~~
#!/bin/bash

# Step 1: Ensure yum-utils is installed for yumdownloader
if ! command -v yumdownloader &> /dev/null
then
    echo "yumdownloader not found. Installing yum-utils package."
    yum install -y yum-utils
fi

# Step 2: Prompt for the package name
echo "Please enter the package name you want to download:(No 'rpm' or architecture suffix required.)"
read package_name

# Step 3: Download the source RPM package to the /root directory
echo "Downloading the source RPM package for $package_name to the /root directory."
yumdownloader --source $package_name --destdir /root

# Check if the download was successful
src_rpm="/root/$package_name*.src.rpm"
if [ ! -f $src_rpm ]; then
    echo "Failed to download the source RPM for $package_name."
    exit 1
fi

# Step 4: Create a new directory in the /root directory named after the package
new_directory="/root/$package_name"
echo "Creating a new directory at $new_directory."
mkdir -p $new_directory

# Step 5: Unpack the source RPM package into the newly created directory
echo "Unpacking the source RPM package to $new_directory."
rpm2cpio $src_rpm | cpio -idmv -D $new_directory

# Step 6: Decompress any tar.xz, tar.bz2, tar.gz, or tgz files found in the directory
echo "Searching for tar.xz, tar.bz2, tar.gz, or tgz files in $new_directory."
cd $new_directory
for tar_file in *.tar.xz *.tar.bz2 *.tar.gz *.tgz; do
    if [[ $tar_file == *.xz ]]; then
        echo "Decompressing the tar.xz file: $tar_file."
        tar -xJf "$tar_file"
    elif [[ $tar_file == *.bz2 ]]; then
        echo "Decompressing the tar.bz2 file: $tar_file."
        tar -xjf "$tar_file"
    elif [[ $tar_file == *.gz ]]; then
        echo "Decompressing the tar.gz file: $tar_file."
        tar -xzf "$tar_file"
    elif [[ $tar_file == *.tgz ]]; then
        echo "Decompressing the tgz file: $tar_file."
        tar zxf "$tar_file"
    fi
done

echo "Script execution completed."
~~~
< RHEL 7 >
~~~
#!/bin/bash
 
# Step 1: Ensure yum-utils is installed for yumdownloader
if ! command -v yumdownloader &> /dev/null
then
    echo "yumdownloader not found. Installing yum-utils package."
    yum install -y yum-utils
fi
 
# Step 2: Prompt for the package name
echo "Please enter the package name you want to download:(No rpm or architecture suffix required.)"
read package_name
 
# Step 3: Download the source RPM package to the /root directory
echo "Downloading the source RPM package for $package_name to the /root directory."
yumdownloader --source $package_name --destdir /root
 
# Check if the download was successful
src_rpm="/root/$package_name*.src.rpm"
if [ ! -f $src_rpm ]; then
    echo "Failed to download the source RPM for $package_name."
    exit 1
fi
 
# Step 4: Create a new directory in the /root directory named after the package
new_directory="/root/$package_name"
echo "Creating a new directory at $new_directory."
mkdir -p $new_directory
 
# Step 5: Move the newly downloaded *.src.rpm file to the new directory created in Step 4
echo "Moving the source RPM package to the new directory and unpacking it."
mv $src_rpm $new_directory
cd $new_directory
rpm2cpio $package_name*.src.rpm | cpio -idmv
 
# Step 6: Decompress any tar.xz, tar.bz2, tar.gz, or tgz files found in the directory
echo "Searching for tar.xz, tar.bz2, tar.gz, or tgz files in $new_directory."
cd $new_directory
for tar_file in *.tar.xz *.tar.bz2 *.tar.gz *.tgz; do
    if [[ $tar_file == *.xz ]]; then
        echo "Decompressing the tar.xz file: $tar_file."
        tar -xJf "$tar_file"
    elif [[ $tar_file == *.bz2 ]]; then
        echo "Decompressing the tar.bz2 file: $tar_file."
        tar -xjf "$tar_file"
    elif [[ $tar_file == *.gz ]]; then
        echo "Decompressing the tar.gz file: $tar_file."
        tar -xzf "$tar_file"
    elif [[ $tar_file == *.tgz ]]; then
        echo "Decompressing the tgz file: $tar_file."
        tar zxf "$tar_file"
    fi
done
 
echo "Script execution completed."
~~~
Or:
After installing the *.src.rpm by `# rpm -ivh *.src.rpm`, you can check the `rpmbuild` folder under the `/root`.