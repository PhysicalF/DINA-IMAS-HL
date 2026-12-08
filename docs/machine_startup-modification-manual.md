# machine_startup modification manual

The DINA actor reads optional startup geometry and the cold-start plasma-current guess from the existing `codeparam_dina.xml` in the run directory. After building an actor with this change, edit the XML and start a new run to change those values.

## Configuration

Place `machine_startup` inside the outer `parameters` element. The ITER example below also lists the values used when the entire group is omitted.

```xml
<machine_startup>
  <r0_m>5.88</r0_m>
  <z0_m>0.0</z0_m>
  <a_m>1.60</a_m>
  <elongation>1.0</elongation>
  <ip_seed_a>1000</ip_seed_a>
  <i_d3d>0</i_d3d>
  <i_iter>1</i_iter>
  <i_smal>0</i_smal>
</machine_startup>
```

| Field | Meaning and unit |
|---|---|
| `r0_m` | Initial radial coordinate of the plasma center, in metres |
| `z0_m` | Initial vertical coordinate of the plasma center, in metres |
| `a_m` | Initial plasma minor radius, in metres |
| `elongation` | Initial ratio of vertical to horizontal half-width, dimensionless |
| `ip_seed_a` | Cold-start plasma-current guess, in amperes |
| `i_d3d` | Legacy DIII-D flag, 0 or 1 |
| `i_iter` | Legacy ITER flag, 0 or 1 |
| `i_smal` | Legacy small-device flag, 0 or 1 |

When the group is present, all eight fields are required. The major radius, minor radius, elongation, and current guess must be positive. The solver receives lengths in centimetres and the current guess in kiloamperes. A restart obtains its plasma state from the input IDS. Device geometry, PF-circuit mapping, and discharge signals still come from the relevant case settings and IDS inputs.

## Source and configuration changes

Before lines refer to ITER upstream `develop` commit [`d68cd63`](https://github.com/iterorganization/DINA-IMAS/commit/d68cd639a023b72ace304207c086747aa0fe6711). After lines refer to the files on this branch. The code blocks include surrounding lines for context.

### 1. `src/scenario/n_matlab_kav.f`

Replace direct startup assignments with a call to machine_startup_config. The original ITER values are the fallback.

**Before**  Lines 2553–2558.

```fortran

!	read (49,*)
	r0=588.d0
	z0=0.d0
	zref=0.d0

```

**After**  Lines 2553–2558.

```fortran

!	read (49,*)
	call machine_startup_config(
     *  r0,z0,eu,eksk,tpl,i_d3d,i_iter,i_smal)
	zref=0.d0

```

**Before**  Lines 2596–2604.

```fortran
	te_h=0.5d0

!	read (49,*)
	i_d3d=0
	i_iter=1
	i_smal=0

!	read (49,*)
	ngra=50
```

**After**  Lines 2596–2599.

```fortran
	te_h=0.5d0

!	read (49,*)
	ngra=50
```

**Before**  Lines 2608–2615.

```fortran

!	read (49,*)
	tpl=1.d0
	bt0=53.0d0
	eu=160.d0
	eksk=1.d0

!	read (49,*)
```

**After**  Lines 2603–2607.

```fortran

!	read (49,*)
	bt0=53.0d0

!	read (49,*)
```

**Before**  Lines 3758–3760.

```fortran
      return
      end

```

**After**  Lines 3750–3784.

```fortran
      return
      end

!     Startup values are stored in DINA's internal units (cm and kA).
      subroutine machine_startup_config(
     *  r0_init,z0_init,a_init,elongation_init,tpl_init,
     *  i_d3d_init,i_iter_init,i_smal_init)
      include 'double.inc'
      include 'machine_startup.inc'

      if (startup_from_xml) then
        r0_init=startup_r0
        z0_init=startup_z0
        a_init=startup_a
        elongation_init=startup_elongation
        tpl_init=startup_ip
        i_d3d_init=startup_i_d3d
        i_iter_init=startup_i_iter
        i_smal_init=startup_i_smal
      else
        r0_init=588.d0
        z0_init=0.d0
        a_init=160.d0
        elongation_init=1.d0
        tpl_init=1.d0
        i_d3d_init=0
        i_iter_init=1
        i_smal_init=0
      end if
      end

      block data machine_startup_defaults
      include 'machine_startup.inc'
      data startup_from_xml /.false./
      end
```

### 2. `src/include/machine_startup.inc`

Declare the values shared by the IMAS XML reader and the DINA solver.

**Before**  The file was absent.

**After**  The complete new file occupies lines 1–8.

```fortran
      real*8 startup_r0, startup_z0, startup_a
      real*8 startup_elongation, startup_ip
      integer startup_i_d3d, startup_i_iter, startup_i_smal
      logical startup_from_xml
      common /dina_startup/ startup_r0, startup_z0, startup_a
      common /dina_startup/ startup_elongation, startup_ip
      common /dina_startup/ startup_i_d3d, startup_i_iter
      common /dina_startup/ startup_i_smal, startup_from_xml
```

### 3. `imas/iwrap/dina_imas/dina_params_imas.f90`

Read the startup group from the existing actor parameter document and convert to the solver's units.

**Before**  Lines 120–123.

```fortran
!call xml2eg_parse_memory(buffer, doc)
call xml2eg_parse_memory(codeparam%parameters_value, doc)


```

**After**  Lines 120–124.

```fortran
!call xml2eg_parse_memory(buffer, doc)
call xml2eg_parse_memory(codeparam%parameters_value, doc)
call read_machine_startup_imas(doc)


```

**Before**  Lines 570–571.

```fortran


```

**After**  Lines 571–640.

```fortran



subroutine read_machine_startup_imas(doc)
    use, intrinsic :: ieee_arithmetic, only: ieee_is_finite
    use xml2eg_mdl, only: xml2eg_get, xml2eg_findelement, type_xml2eg_document, type_xml2eg_element
    implicit none
    include 'machine_startup.inc'

    type(type_xml2eg_document), intent(inout) :: doc
    type(type_xml2eg_element) :: section

    call xml2eg_findelement(doc, 'machine_startup', section)
    startup_from_xml = .not. section%error
    if (.not. startup_from_xml) return

    startup_r0 = 100.d0 * startup_real('r0_m')
    startup_z0 = 100.d0 * startup_real('z0_m')
    startup_a = 100.d0 * startup_real('a_m')
    startup_elongation = startup_real('elongation')
    startup_ip = 0.001d0 * startup_real('ip_seed_a')
    if (startup_r0 <= 0.d0) call invalid_startup('r0_m')
    if (startup_a <= 0.d0) call invalid_startup('a_m')
    if (startup_elongation <= 0.d0) call invalid_startup('elongation')
    if (startup_ip <= 0.d0) call invalid_startup('ip_seed_a')
    startup_i_d3d = startup_flag('i_d3d')
    startup_i_iter = startup_flag('i_iter')
    startup_i_smal = startup_flag('i_smal')

contains
    function startup_text(name) result(value)
        character(len=*), intent(in) :: name
        character(len=64) :: value
        logical :: missing

        value = ''
        call xml2eg_get(doc, 'machine_startup/' // name, value, missing)
        if (missing .or. len_trim(value) == 0) call invalid_startup(name)
        if (scan(value, ',;/*') /= 0) call invalid_startup(name)
    end function

    real*8 function startup_real(name)
        character(len=*), intent(in) :: name
        character(len=64) :: value
        integer :: status

        value = startup_text(name)
        read (value, *, iostat=status) startup_real
        if (status /= 0) call invalid_startup(name)
        if (.not. ieee_is_finite(startup_real)) call invalid_startup(name)
    end function

    integer function startup_flag(name)
        character(len=*), intent(in) :: name
        character(len=64) :: value
        integer :: status

        value = startup_text(name)
        read (value, *, iostat=status) startup_flag
        if (status /= 0) call invalid_startup(name)
        if (startup_flag < 0 .or. startup_flag > 1) call invalid_startup(name)
    end function

    subroutine invalid_startup(name)
        character(len=*), intent(in) :: name

        write (*, '(a)') 'Invalid or missing codeparam_dina.xml parameter: machine_startup/' // name
        stop 1
    end subroutine
end subroutine
```

### 4. `imas/iwrap/dina_imas/code_parameters.xsd`

Declare machine_startup as an optional group with eight required elements when present.

**Before**  Lines 38–41.

```xml
		 <xs:element ref="Ics1_eob" minOccurs="0"/>
		 <xs:element ref="rms_noise" minOccurs="0"/>
		 <xs:element ref="gaps" minOccurs="0"/>
		 <xs:element ref="circuit" minOccurs="0"/>
```

**After**  Lines 38–42.

```xml
		 <xs:element ref="Ics1_eob" minOccurs="0"/>
		 <xs:element ref="rms_noise" minOccurs="0"/>
         <xs:element ref="machine_startup" minOccurs="0"/>
		 <xs:element ref="gaps" minOccurs="0"/>
		 <xs:element ref="circuit" minOccurs="0"/>
```

**Before**  Lines 44–47.

```xml
   </xs:element>

   <xs:complexType name="gaps_description">
	   <xs:all>
```

**After**  Lines 45–63.

```xml
   </xs:element>

   <xs:element name="machine_startup">
     <xs:complexType>
       <xs:all>
         <xs:element name="r0_m" type="xs:double"/>
         <xs:element name="z0_m" type="xs:double"/>
         <xs:element name="a_m" type="xs:double"/>
         <xs:element name="elongation" type="xs:double"/>
         <xs:element name="ip_seed_a" type="xs:double"/>
         <xs:element name="i_d3d" type="integer_flag"/>
         <xs:element name="i_iter" type="integer_flag"/>
         <xs:element name="i_smal" type="integer_flag"/>
       </xs:all>
     </xs:complexType>
   </xs:element>

   <xs:complexType name="gaps_description">
	   <xs:all>
```

### 5. `machines/iter/15MA_40ka/codeparam_dina.xml`

Add the original ITER values as an explicit example.

**Before**  Lines 1–4.

```xml
<?xml version="1.0" ?>
<parameters>
   <kpr>1</kpr>
   <tt_kavin>3.5</tt_kavin>
```

**After**  Lines 1–14.

```xml
<?xml version="1.0" ?>
<parameters>
   <machine_startup>
     <r0_m>5.88</r0_m>
     <z0_m>0.0</z0_m>
     <a_m>1.60</a_m>
     <elongation>1.0</elongation>
     <ip_seed_a>1000</ip_seed_a>
     <i_d3d>0</i_d3d>
     <i_iter>1</i_iter>
     <i_smal>0</i_smal>
   </machine_startup>
   <kpr>1</kpr>
   <tt_kavin>3.5</tt_kavin>
```
