# OpenTabletDriver-udev

## Usage
```bash
otd-udev [options] <config/directory> <rules/output.rules>
```

### 

### Options

- `--verbose` (`-v`)
    > Shows verbose output, listing every rule as it is created.

- `--libinput-override` (`-l`)
    > Applies the experimental libinput override.
    > This disables the native libinput driver that many tablets operate on, however it seems to have inconsistent results.